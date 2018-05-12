# AcraServer

AcraServer is a very important part of Acra — it is the server responsible for decrypting all the database responses and forwarding them back to clients.

# How AcraServer works

- Upon the first AcraConnector connection, AcraServer does not connect to the database and sits in the waiting mode instead. The type of the database is defined by setting `postgresql` or `mysql` fields to true. By default, AcraServer is trying to connect to PostgreSQL.
- If application client is connecting to the database with SSL enabled (`sslmode` values either allowed or required), you should define `tls_sni` field for AcraServer. It indicates database hostname that AcraServer checks during TLS handshake on the connection attempt.
- When the first AcraConnector connection arrives, AcraServer initialises secure communication.
   * By default, communication is based on [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem). During the initialisation stage, AcraConnector sends its ID within the Secure Session protocol, whereas AcraServer tries to find the public key `<id>.pub` and private key `<id>_server`, which should be in `.acrakeys` or wherever the `keys_dir` parameter points to. If such keys are found, AcraServer is able to establish the connection.
   * Another option is to use TLS connection (it can be enabled by setting `tls` flag to `true`). AcraServer requires the path to keys and certificates: `tls_ca` is the path to root certificate; `tls_cert` is the path to TLS server certificate and `tls_key` is the path to TLS server key. Bear in mind that you need explicitly set the `client_id` as currently, AcraServer can only process zoneless connections when using a single `client_id`. 
- After a successful initialisation of the session, AcraServer creates a database connection via `--db_host`/`--db_port` parameters and starts forwarding all the requests coming from AcraConnector into the database. Upon receiving the answer, AcraServer attempts to decrypt `zone_id` and AcraStruct. If Zones are disabled, the stream only gets parsed for AcraStruct. If AcraStruct was not detected, the response of the database will be passed 'as is'.
- If AcraStruct was recognised (with or without a Zone), AcraServer will attempt to unpack the AcraStruct and to decrypt the payload. After that, AcraServer will replace the AcraStruct with the decrypted payload, change the packet's length, and return the answer to the application via AcraConnector. Acra allows users to combine several Zones and Zone-dependent AcraStructs into one query — the only rule is that for each AcraStruct an attempt at decryption will be made (using the Zone key that corresponds to the latest preceding matching Zone_id).
- If AcraServer detects a [poison record](https://github.com/cossacklabs/acra/wiki/Intrusion-detection) within the AcraStruct's decryption stream, AcraServer will either shut down the decryption, run an alarm script, or do both, depending on the pre-set parameters.  
- Every incoming request to AcraServer is passed through [AcraCensor (Acra's firewall)](https://github.com/cossacklabs/acra/wiki/acracensor). AcraCensor will pass allowed queries and return error on forbidden ones. Rules are configured and stored in `yaml` file.
- The cycle loops and repeats ∞.

# AcraServer CLI reference

```
-auth_keys ./acra-authmanager --set --user <user> --pwd <pwd>
  	Path to basic auth passwords. To add user, use: ./acra-authmanager --set --user <user> --pwd <pwd> (default "configs/auth.keys")
-client_id string
  	Expected client id of acra-connector in mode without encryption
-close_connections_timeout int
  	Time that acra-server will wait (in seconds) on restart before closing all connections (default 10)
-commands_port int
  	Port for AcraServer for http api (default 9090)
-config string
  	path to config
-connection_api_string string
  	Connection string for api like tcp://x.x.x.x:yyyy or unix:///path/to/socket (default "tcp://0.0.0.0:9090/")
-connection_string string
  	Connection string like tcp://x.x.x.x:yyyy or unix:///path/to/socket (default "tcp://0.0.0.0:9393/")
-d	Turn on debug logging
-db_host string
  	Host to db
-db_port int
  	Port to db (default 5432)
-ds
  	Turn on http debug server
-dumpconfig
  	dump config
-enable_http_api
  	Enable HTTP API
-escape_bytea
  	Escape format for Postgresql bytea data
-hex_bytea
  	Hex format for Postgresql bytea data (default)
-host string
  	Host for AcraServer (default "0.0.0.0")
-injectedcell
  	Acrastruct may be injected into any place of data cell
-keys_dir string
  	Folder from which will be loaded keys (default ".acrakeys")
-logging_format string
  	Logging format: plaintext, json or CEF (default "plaintext")
-mysql
  	Handle MySQL connections
-no_encryption
  	Use raw transport (tcp/unix socket) between acra-server and acra-connector/client (don't use this flag if you not connect to database with ssl/tls
-poisonscript string
  	Execute script on detecting poison record
-poisonshutdown
  	Stop on detecting poison record
-port int
  	Port for AcraServer (default 9393)
-postgresql
  	Handle Postgresql connections (default true)
-server_id string
  	Id that will be sent in secure session (default "acra_server")
-tls
  	Use tls to encrypt transport between acra-server and acra-connector/client
-tls_ca string
  	Path to root certificate
-tls_cert string
  	Path to tls server certificate
-tls_key string
  	Path to tls server key
-tls_sni string
  	Expected Server Name (SNI)
-v	Log to stderr
-wholecell
  	Acrastruct will stored in whole data cell (default true)
-zonemode
  	Turn on zone mode
```

## Configuration files

All these parameters are available via a YAML-file which you can feed through `--config` CLI argument. You can take a look at a YAML-file [here](https://github.com/cossacklabs/acra/blob/master/configs/acra-server.yaml). You can copy the example config (`$REPO_DIR/configs/acra-server.conf` or from GOPATH `$GOPATH/src/github.com/cossacklabs/acra/configs/acra-server.conf`), or generate one yourself.
Use: 

```
$GOPATH/bin/acra-server --dumpflags > acra-server.conf
```
and then run: 
```
$GOPATH/bin/acra-server --config=acra-server.conf
```