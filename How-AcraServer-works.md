# AcraServer

AcraServer is a very important part of Acra — it is the server responsible for decrypting all the database responses and forwarding them back to clients.

# How AcraServer works

- Upon the first AcraProxy connection, AcraServer does not connect to the database and sits in wait mode instead.
- When the first AcraProxy connection arrives, AcraServer initialises [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem). During the initialisation, AcraProxy sends its ID within Secure Session protocol, whereas AcraServer tries to find the public key `<id>.pub` and private key `<id>_server`, which should be in `.acrakeys` or wherever the `keys_dir` parameter points to. If such keys are found, AcraServer is able to establish the connection. 
- After a successful initialisation of the session, AcraServer creates a database connection via `--db_host`/`--db_port` parameters and starts forwarding all the requests coming from AcraProxy into the database. Upon receiving the answer, AcraServer attempts to decrypt Zone_id and AcraStruct. If Zones are disabled, the stream only gets parsed for AcraStruct. If AcraStruct was not detected, the response of the database will be passed 'as is'.
- If AcraStruct was recognised (with or without a Zone), AcraServer will attempt to unpack the AcraStruct and to decrypt the payload. After that, AcraServer will replace the AcraStruct with the decrypted payload, change the packet's length, and return the answer to the application via AcraProxy. Acra allows users to combine several Zones and Zone-dependent AcraStructs into one query — the only rule is that for each AcraStruct an attempt at decryption will be made (using the Zone key that corresponds to the latest preceding matching Zone_id). 
- If AcraServer detects a [poison record](https://github.com/cossacklabs/acra/wiki/Intrusion-detection) within the AcraStruct's decryption stream, AcraServer will either shut down the decryption, run an alarm script, or do both, depending on the pre-set parameters.  
- The cycle loops and repeats ∞.

# AcraServer CLI reference

```
  --client_id
  	Expected client id of acraproxy in mode without encryption
--commands_port
  	Port for AcraServer for http api (default 9090)
--config
  	path to config
--connection_api_string
  	Connection string for api like tcp://x.x.x.x:yyyy or unix:///path/to/socket (default "tcp://0.0.0.0:9090/")
--connection_string
  	Connection string like tcp://x.x.x.x:yyyy or unix:///path/to/socket (default "tcp://0.0.0.0:9393/")
-d	Turn on debug logging
--db_host
  	Host to db
--db_port
  	Port to db (default 5432)
--disable_http_api
  	Disable http api
-ds
  	Turn on http debug server
--dumpconfig
  	dump config
--escape_bytea
  	Escape format for Postgresql bytea data
--hex_bytea
  	Hex format for Postgresql bytea data (default)
--host
  	Host for AcraServer (default "0.0.0.0")
--injectedcell
  	Acrastruct may be injected into any place of data cell
--keys_dir
  	Folder from which will be loaded keys (default ".acrakeys")
--no_encryption
  	Use raw transport (tcp/unix socket) between acraserver and acraproxy/client (don't use this flag if you not connect to database with ssl/tls
--poisonscript
  	Execute script on detecting poison record
--poisonshutdown
  	Stop on detecting poison record
--port
  	Port for AcraServer (default 9393)
--server_id
  	Id that will be sent in secure session (default "acra_server")
--tls
  	Use tls to encrypt transport between acraserver and acraproxy/client
--tls_ca
  	Path to root certificate
--tls_cert
  	Path to tls server certificate
--tls_key
  	Path to tls server key
--tls_sni
  	Expected Server Name (SNI)
-v	Log to stdout
--wholecell
  	Acrastruct will stored in whole data cell (default true)
--zonemode
  	Turn on zone mode
```

## Configuration files

All these parameters are available via a YAML-file which you can feed through `--config` CLI argument. You can take a look at a YAML-file [here](https://github.com/cossacklabs/acra/blob/master/configs/acraserver.yaml). You can copy the example config (`$REPO_DIR/configs/acraserver.conf` or from GOPATH `$GOPATH/src/github.com/cossacklabs/acra/configs/acraserver.conf`), or generate one yourself.       
Use: 

```
$GOPATH/bin/acraserver --dumpflags > acraserver.conf
```
and then run: 
```
$GOPATH/bin/acraserver --config=acraserver.conf
```