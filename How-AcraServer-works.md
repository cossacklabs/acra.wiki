# AcraServer

AcraServer is a very important part of Acra - it is the server responsible for decrypting all database responses and forwarding them back to clients.

# How AcraServer works

- Upon first AcraProxy connection, AcraServer does not connect to the database and sits in wait mode.
- When first AcraProxy connection arrives, AcraServer initializes Secure Session. During the initialization, AcraProxy sends its id within Secure Session protocol, whereas AcraServer tries to find public key `<id>.pub` and private key `<id>_server`, which should be in `.acrakeys` or wherever `keys_dir` parameter points to. If such keys are found, AcraServer is able to establish the connection. 
- After a successful session initialization, AcraServer creates database connection
 via `--db_host`/`--db_port` parameters and starts forwarding all the requests coming 
 from AcraProxy into the database. Upon receiving the answer, AcraServer attempts
  to decrypt Zone_id and AcraStruct. If zones are disabled, stream gets parsed 
  only for AcraStruct. If AcraStruct was not detected, database response will be 
  passed 'as is'.
- If AcraStruct was recognised (with or without zone), AcraServer will attempt to 
unpack the AcraStruct and to decrypt the payload. After that, AcraServer will replace 
the AcraStruct with the decrypted payload, change the packet length, and return the answer
 to the application via AcraProxy. Acra allows users to combine several zones and 
 zone-dependent AcraStructs into one query - the only rule is that for each AcraStruct 
 an attempt at decryption will be made, using the zone key that corresponds to the latest preceding matching zone_id. 
- If AcraServer detects poison record within AcraStruct decryption stream, 
depending on the pre-set parameters, AcraServer will either shut down the decryption, run an alarm script, or do both. 
- Loop, repeat.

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

All these parameters are available via YAML-file, which you can feed through `--config` CLI argument. You can take a look at a YAML-file [here](https://github.com/cossacklabs/acra/blob/master/configs/acraserver.yaml). You can copy the example config ($REPO_DIR/configs/acraserver.conf or from GOPATH $GOPATH/src/github.com/cossacklabs/acra/configs/acraserver.conf), or generate one yourself. Use: 

```
$GOPATH/bin/acraserver --dumpflags > acraserver.conf
```
and then run: 
```
$GOPATH/bin/acraserver --config=acraserver.conf
```