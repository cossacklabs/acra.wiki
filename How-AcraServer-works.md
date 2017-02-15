# AcraServer

AcraServer is main entity within Acra: it is a server responsible for decrypting all database responses and forwarding them back to clients.

# How AcraServer works

- Upon first AcraProxy connection, AcraServer does not connect to database and 
sits in wait mode.
- When first AcraProxy connection arrives, AcraServer initializes Secure Session. 
During initialization, AcraProxy sends it's id within Secure Session protocol, 
whereas AcraServer tries to find public key `<id>.pub` and private key `<id>_server` 
which should be in `.acrakeys` or wherever `keys_dir` parameter points to. If
 such keys are found, AcraServer is able to establish the connection. 
- After successful session initialization, AcraServer creates database connection
 via `--db_host`/`--db_port` parameters and starts forwarding all requests coming 
 from AcraProxy into the database. Upon receiving the answer, AcraServer attempts
  to decrypt Zone_id and AcraStruct. If zones are disabled, stream gets parsed 
  for only AcraStruct. If AcraStruct was not detected, database response will be 
  passed as is.
- If AcraStruct was recognized (with or without zone), AcraServer will attempt 
unpacking AcraStruct and decrypt payload. After that, AcraServer will replace 
the AcraStruct with decrypted payload, change packet length and return the answer
 to application via AcraProxy. Acra allows users to combine several zones and 
 zone-dependent AcraStructs in one query - the only rule is that each AcraStruct 
 will be attempted to decrypt with zone key, that corresponds to latest preceeding
  matched zone_id. 
- If AcraServer detects Poison record within AcraStruct decryption stream, 
depending on parametetrs, AcraServer will either shut down decryption, run alarm 
script, or do both. 
- Loop, repeat

# AcraServer CLI reference

```
  --commands_port int
        Port for AcraServer for http api (default 9090)
  --config string
        path to config
  -d    Turn on debug logging
  --db_host string
        Host to db
  --db_port int
        Port to db (default 5432)
  --disable_zone_api
        Disable zone http api
  -ds
        Turn on http debug server
  --dumpconfig
        dump config
  --escape_bytea
        Escape format for Postgresql bytea data
  --hex_bytea
        Hex format for Postgresql bytea data (default)
  --host string
        Host for AcraServer (default "0.0.0.0")
  --injectedcell
        Acrastruct may be injected into any place of data cell
  --keys_dir string
        Folder from which will be loaded keys (default ".acrakeys")
  --poisonscript string
        Execute script on detecting poison record
  --poisonshutdown
        Stop on detecting poison record
  --port int
        Port for AcraServer (default 9393)
  --server_id string
        Id that will be sent in secure session (default "acra_server")
  -v    Log to stdout
  --wholecell
        Acrastruct will stored in whole data cell (default true)
  --zonemode
        Turn on zone mode
```

## Configuration files

All these parameters are available via YAML-file, which you can feed through `--config` CLI argument. You can take a look at sample one [here](https://github.com/cossacklabs/acra/blob/master/configs/acraserver.yaml). You can copy example config ($REPO_DIR/configs/acraserver.conf or from GOPATH $GOPATH/src/github.com/cossacklabs/acra/configs/acraserver.conf) or generate yourself using: 

```
$GOPATH/bin/acraserver --dumpflags > acraserver.conf
```
then running 
```
$GOPATH/bin/acraserver --config=acraserver.conf
```