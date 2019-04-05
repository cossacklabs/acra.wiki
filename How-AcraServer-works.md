| :warning: Attention! This documentation is for Acra v0.82.0. Please visit [Cossack Labs Documentation Server: How AcraServer works](https://docs.cossacklabs.com/pages/documentation-acra/#how-acraserver-works) for the latest version of this documentation page.  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# AcraServer

AcraServer is a very important part of Acra — it is the server responsible for decrypting all the database responses and forwarding them back to clients.

# How AcraServer works

- Upon the first AcraConnector connection, AcraServer does not automatically connect to the database and sits in the waiting mode instead. The type of the database is defined by setting `postgresql_enable` or `mysql_enable` fields to `true`. By default, AcraServer is trying to connect to PostgreSQL.
- If the client application is connecting to the database where SSL is enabled (`sslmode` values either allowed or required), you should define `tls_db_sni` field for AcraServer. It indicates database hostname that AcraServer checks during the TLS handshake on the connection attempt.
- When the first AcraConnector connection arrives, AcraServer initialises secure communication.
   * By default, communication is based on [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem). During the initialisation stage, AcraConnector sends its ID within the Secure Session protocol, whereas AcraServer tries to find the public key `<id>.pub` and private key `<id>_server`, which should be in `.acrakeys` or wherever the `keys_dir` parameter points to. If such keys are found, AcraServer is able to establish the connection.
   * Another option is to use TLS connection (can be enabled by setting `acraconnector_tls_transport_enable` flag to `true`). AcraServer requires the path to the keys and certificates: `tls_ca` is the path to root certificate; `tls_cert` is the path to TLS server certificate and `tls_key` is the path to TLS server key. Bear in mind that you need to explicitly set the `client_id` as currently AcraServer can only process zoneless connections when a single `client_id` is used. 
- After a successful session initialisation, AcraServer creates a database connection via `--db_host`/`--db_port` parameters and starts forwarding all the requests coming from AcraConnector into the database. Upon receiving the answer, AcraServer attempts to decrypt `zone_id` and AcraStruct. If Zones are disabled, the stream only gets parsed for AcraStruct. If AcraStruct was not detected, the response of the database will be passed 'as is'.
- If AcraStruct was recognised (with or without a Zone), AcraServer will attempt to unpack the AcraStruct and to decrypt the payload. After that, AcraServer will replace the AcraStruct with the decrypted payload, change the packet's length, and return the answer to the application via AcraConnector. Acra allows users to combine several Zones and Zone-dependent AcraStructs into one query — the only rule is that for each AcraStruct an attempt at decryption will be made (using the Zone key that corresponds to the latest preceding matching Zone_id). AcraServer reads decryption keys from key folder and stores them in memory in encrypted form. It uses LRU cache to increase performance by keeping only the actively used keys in the memory. The size of LRU cache can be configured depending on your server’s load.
- If AcraServer detects a [poison record](https://github.com/cossacklabs/acra/wiki/Intrusion-detection) within the AcraStruct's decryption stream, AcraServer logs the detection and either perfroms a shut down on itself, or runs an alarm script and returns the decrypted data, depending on the pre-set parameters (`poison_run_script_file`, `poison_shutdown_enable`).  
- Every incoming request to AcraServer is passed through [AcraCensor (Acra's firewall)](https://github.com/cossacklabs/acra/wiki/acracensor). AcraCensor will let through the allowed queries and return error on the forbidden ones. Rules are configured and stored in a `yaml` file.
- The cycle loops and repeats ∞.

# Getting started with AcraServer

### 1a. Launch using Docker (the fastest way to try AcraServer)
> Note: Using Docker is recommended for testing purposes only. Please don't rely on Docker in real-life production settings.    
> Note: The following examples focus on using AcraServer, AcraConnector and AcraWriter with PostgreSQL, but Acra also supports MySQL.

Clone the Acra repository, build images and start Docker compose with PostgreSQL, AcraServer, AcraConnector, and Secure Session between them:

```
git clone https://github.com/cossacklabs/acra.git
make docker
docker-compose -f docker-compose.pgsql-nossl-server-ssession-connector.yml up
```

Okay, now the basic infrastructure is all set up, all components are connected, and keys are placed in the appropriate folder.

Now, move to step 2 – [launch AcraServer](https://github.com/cossacklabs/acra/wiki/How-AcraServer-works#2-launching-acraserver).


### 1b. Manual launch

> Note: Skip this if you used the Docker method described above.

- Install the dependencies: [Themis](https://www.github.com/cossacklabs/themis) cryptographic library: 

```
git clone https://github.com/cossacklabs/themis.git
cd themis
make
sudo make install
```

- Install AcraServer:

```
go get github.com/cossacklabs/acra/cmd/acra-server
```

> Note: All the commands starting with 'go' are meant to be executed from the 'acra' folder (the folder with the repository code).

- Install the key generation utility:

```
go get github.com/cossacklabs/acra/cmd/acra-keymaker
```

- Use `acra-keymaker` to generate master key into the `master.key` file and assign it into the environment variable like this:
```
$GOPATH/bin/acra-keymaker --generate_master_key=master.key
export ACRA_MASTER_KEY=`cat master.key | base64`
``` 

Read more about different types of keys used in Acra on the [Key Management](https://github.com/cossacklabs/acra/wiki/Key-Management) page.

- Generate transport keys and storage keys:

```
$GOPATH/bin/acra-keymaker --client_id=client_name --generate_acraserver_keys
$GOPATH/bin/acra-keymaker --client_id=client_name --generate_acrawriter_keys
```

The client_id of the key should be longer than 5 characters. It is used as an identifier for the [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) connection between AcraConnector and AcraServer.

The generated transport keypair `client_name_server` and `client_name_server.pub` will appear in .acrakeys (or anywhere you ask with `--keys_output_dir=/path/to/dir` argument). It's used to establish Secure Session connection between AcraConnector and AcraServer.

The keypair for AcraWriter has two keys: public, that is used on AcraWriter side to encrypt data into AcraStruct, and private, used by AcraServer to decrypt AcraStructs. Their names are: `client_storage` and `client_storage.pub`.


- Exchange public keys:
  - You should take public key of AcraConnector `client_name.pub` and put it into the corresponding folder (.acrakeys) on AcraServer. 
  - You should put AcraServer's transport public key (called `client_name_server.pub`) to AcraConnector's key folder (`.acrakeys` or anything you chose in `--keys_output_dir`).
  - You should embed AcraServer's storage public key (called `client_storage.pub`) into AcraWriter client library.

### 2. Launching AcraServer

A one-line command that takes many parameters :)

By default, AcraServer is ready to talk with AcraConnector and PostgreSQL database:

```
$GOPATH/bin/acra-server --client_id=client_name --incoming_connection_host=acra.connector.host --incoming_connection_port=9393 --db_host=postgresql.db.host --db_port=5432
```

AcraServer is just one part of the whole, read about the [AcraConnector setup](https://github.com/cossacklabs/acra/wiki/AcraConnector-and-AcraWriter) to put it all together.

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
    Expected client ID of AcraConnector in mode without encryption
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
--keystore_cache_size
    Count of keys that will be stored in in-memory LRU cache in encrypted form. 0 - no limits, -1 - turn off cache
--logging_format
    Logging format: plaintext, json or CEF (default "plaintext")
--mysql_enable
    Handle MySQL connections
--pgsql_escape_bytea
    Escape format for Postgresql bytea data
--pgsql_hex_bytea
    Hex format for Postgresql bytea data (default)
--poison_detect_enable
    Turn on poison record detection, if server shutdown is disabled, AcraServer logs the poison record detection and returns decrypted data (default true)
--poison_run_script_file
    On detecting poison record: log about poison record detection, execute script, return decrypted data
--poison_shutdown_enable
    On detecting poison record: log about poison record detection, stop and shutdown
--postgresql_enable
    Handle Postgresql connections (default true)
--prometheus_metrics_address
    URL of Prometheus server for AcraConnector to upload stats and metrics (upload address is <URL>/metrics)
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

All these parameters are available in a yaml-file which you can feed to the system through `--config_file` CLI argument. You can take a look at an example configuration file in [config/acra-server.yaml](https://github.com/cossacklabs/acra/blob/master/configs/acra-server.yaml). You can copy the example config (`$REPO_DIR/configs/acra-server.yaml` or from GOPATH `$GOPATH/src/github.com/cossacklabs/acra/configs/acra-server.yaml`). You can also generate one yourself. Use: 

```
$GOPATH/bin/acra-server --dump_config > acra-server.yaml
```
and then run: 
```
$GOPATH/bin/acra-server --config_file=acra-server.yaml
```
      
| :warning: Another reminder! This documentation is for Acra v0.82.0. For the latest documentation, example projects, tutorials, demos, and additional materials please visit [Cossack Labs Documentation Server](https://docs.cossacklabs.com/products/acra/).  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|