# AcraServer

AcraServer is a very important part of Acra — it is the server responsible for decrypting all the database responses and forwarding them back to clients.

# How AcraServer works

- Upon the first AcraConnector connection, AcraServer does not connect to the database and sits in the waiting mode instead. The type of the database is defined by setting `postgresql_enable` or `mysql_enable` fields to true. By default, AcraServer is trying to connect to PostgreSQL.
- If client application is connecting to the database with SSL enabled (`sslmode` values either allowed or required), you should define `tls_db_sni` field for AcraServer. It indicates database hostname that AcraServer checks during TLS handshake on the connection attempt.
- When the first AcraConnector connection arrives, AcraServer initialises secure communication.
   * By default, communication is based on [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem). During the initialisation stage, AcraConnector sends its ID within the Secure Session protocol, whereas AcraServer tries to find the public key `<id>.pub` and private key `<id>_server`, which should be in `.acrakeys` or wherever the `keys_dir` parameter points to. If such keys are found, AcraServer is able to establish the connection.
   * Another option is to use TLS connection (it can be enabled by setting `acraconnector_tls_transport_enable` flag to `true`). AcraServer requires the path to keys and certificates: `tls_ca` is the path to root certificate; `tls_cert` is the path to TLS server certificate and `tls_key` is the path to TLS server key. Bear in mind that you need explicitly set the `client_id` as currently, AcraServer can only process zoneless connections when using a single `client_id`. 
- After a successful initialisation of the session, AcraServer creates a database connection via `--db_host`/`--db_port` parameters and starts forwarding all the requests coming from AcraConnector into the database. Upon receiving the answer, AcraServer attempts to decrypt `zone_id` and AcraStruct. If Zones are disabled, the stream only gets parsed for AcraStruct. If AcraStruct was not detected, the response of the database will be passed 'as is'.
- If AcraStruct was recognised (with or without a Zone), AcraServer will attempt to unpack the AcraStruct and to decrypt the payload. After that, AcraServer will replace the AcraStruct with the decrypted payload, change the packet's length, and return the answer to the application via AcraConnector. Acra allows users to combine several Zones and Zone-dependent AcraStructs into one query — the only rule is that for each AcraStruct an attempt at decryption will be made (using the Zone key that corresponds to the latest preceding matching Zone_id).
- If AcraServer detects a [poison record](https://github.com/cossacklabs/acra/wiki/Intrusion-detection) within the AcraStruct's decryption stream, AcraServer will either shut down the decryption, run an alarm script, or do both, depending on the pre-set parameters (`poison_run_script_file`, `poison_shutdown_enable`).  
- Every incoming request to AcraServer is passed through [AcraCensor (Acra's firewall)](https://github.com/cossacklabs/acra/wiki/acracensor). AcraCensor will pass allowed queries and return error on forbidden ones. Rules are configured and stored in `yaml` file.
- The cycle loops and repeats ∞.

# AcraServer CLI reference

```
--acracensor_config_file
    Path to AcraCensor configuration file
--acraconnector_tls_transport_enable
    Use tls to encrypt transport between AcraServer and AcraConnector/client
--acraconnector_transport_encryption_disable
    Use raw transport (tcp/unix socket) between AcraServer and AcraConnector/client (don't use this flag if you not connect to database with ssl/tls
--acrastruct_injectedcell_enable
    Acrastruct may be injected into any place of data cell
--acrastruct_wholecell_enable
    Acrastruct will stored in whole data cell (default true)
--auth_keys
    Path to basic auth passwords. To add user, use: `./acra-authmanager --set --user <user> --pwd <pwd>` (default "configs/auth.keys")
--client_id
    Expected client id of AcraConnector in mode without encryption
--config_file
    path to config
-d  Turn on debug logging
--db_host
    Host to db
--db_port
    Port to db (default 5432)
-ds
    Turn on http debug server
--dump_config
    dump config
--http_api_enable
    Enable HTTP API
--incoming_connection_api_port
    Port for AcraServer for HTTP API (default 9090)
--incoming_connection_api_string
    Connection string for api like tcp://x.x.x.x:yyyy or unix:///path/to/socket (default "tcp://0.0.0.0:9090/")
--incoming_connection_close_timeout
    Time that AcraServer will wait (in seconds) on restart before closing all connections (default 10)
--incoming_connection_host
    Host for AcraServer (default "0.0.0.0")
--incoming_connection_port
    Port for AcraServer (default 9393)
--incoming_connection_string
    Connection string like tcp://x.x.x.x:yyyy or unix:///path/to/socket (default "tcp://0.0.0.0:9393/")
--keys_dir
    Folder from which will be loaded keys (default ".acrakeys")
--logging_format
    Logging format: plaintext, json or CEF (default "plaintext")
--mysql_enable
    Handle MySQL connections
--pgsql_escape_bytea
    Escape format for Postgresql bytea data
--pgsql_hex_bytea
    Hex format for Postgresql bytea data (default)
--poison_run_script_file
    Execute script on detecting poison record
--poison_shutdown_enable
    Stop on detecting poison record
--postgresql_enable
    Handle Postgresql connections (default true)
--securesession_id
    Id that will be sent in secure session (default "acra_server")
--tls_auth
    Set authentication mode that will be used in TLS connection with Postgresql. Values in range 0-4 that set auth type (https://golang.org/pkg/crypto/tls/#ClientAuthType). Default is tls.RequireAndVerifyClientCert (default 4)
--tls_ca
    Path to root certificate which will be used with system root certificates to validate Postgresql's and AcraConnector's certificate
--tls_cert
    Path to tls certificate
--tls_db_sni
    Expected Server Name (SNI) from Postgresql
--tls_key
    Path to private key that will be used in TLS handshake with AcraConnector as server's key and Postgresql as client's key
-v  Log to stderr
--zonemode_enable
    Turn on zone mode
```

## Configuration files

All these parameters are available via a YAML-file which you can feed through `--config_file` CLI argument. You can take a look at a example configuration file in [config/acra-server.yaml](https://github.com/cossacklabs/acra/blob/master/configs/acra-server.yaml). You can copy the example config (`$REPO_DIR/configs/acra-server.yaml` or from GOPATH `$GOPATH/src/github.com/cossacklabs/acra/configs/acra-server.yaml`), or generate one yourself.
Use: 

```
$GOPATH/bin/acra-server --dump_config > acra-server.yaml
```
and then run: 
```
$GOPATH/bin/acra-server --config_file=acra-server.yaml
```
