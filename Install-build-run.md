## Step 1. install themis

```
git clone https://github.com/cossacklabs/themis.git
cd themis
make
sudo make install
```

## Step 2. build acraserver 

```
go get github.com/cossacklabs/acra/cmd/acraserver
```

## Step 3. build acraproxy

```
go get github.com/cossacklabs/acra/cmd/acraproxy
```

## Step 4. Generate Acraserver key for AcraProxy

Let's say our AcraProxy id is `test_id`:

```
go get github.com/cossacklabs/acra/cmd/acra_genkeys
$GOPATH/bin/acra_genkeys --client_id=test_id --acraserver
```

`acra_genkeys` will generate 2 keypairs into `.acrakeys` (or any other, given as 
parameter `--output=/path/to/dir`). You will later need `test_id_server.pub` 
from this keypair for AcraProxy.

## Step 5. Generate AcraProxy keys for AcraServer

Similarly, keys for AcraProxy are generated (and `test_id.pub` should go to 
`.acrakeys` of AcraServer).

# Launching AcraServer

> Warning. Syntax is subject to change in nearest version: right now it 
replicates first production prototype. If you bind anything to this syntax, 
mind of possible changes in nearest future.

> Warning. AcraServer works only when ssl=false in postgresql.conf

```
$GOPATH/bin/acraserver --db_host=127.0.0.1
```
Also you can run with options from config. You can copy example config 
(`$REPO_DIR/configs/acraserver.conf` or from GOPATH 
`$GOPATH/src/github.com/cossacklabs/acra/configs/acraserver.conf`) or generate yourself
```
$GOPATH/bin/acraserver --dumpflags > acraserver.conf
```
and run
```
$GOPATH/bin/acraserver --config=acraserver.conf
```

### Quick launch with zones enabled

```
$GOPATH/bin/acraserver --db_host=127.0.0.1 --zonemode
```

### Poison records handling

Shut down if poison record is enabled:

```
$GOPATH/bin/acraserver --db_host=127.0.0.1 --poisonshutdown
```

Run a script if poison record is matched in input stream:

```
$GOPATH/bin/acraserver --db_host=127.0.0.1 --poisonscript=/path/to/file
```

Shut down and run a script: 

```
$GOPATH/bin/acraserver --db_host=127.0.0.1 --poisonscript=/path/to/file --poisonshutdown
```

### Logging

```
$GOPATH/bin/acraserver --db_host=127.0.0.1 -v
```

### Explicit server_id

```
$GOPATH/bin/acraserver --db_host=127.0.0.1 --server_id=some_name
```

Used as identifier for Secure Session between AcraProxy and AcraServer, 
can be used to check correctness of AcraProxy setup.

### Listen on custom port

```
$GOPATH/bin/acraserver --db_host=127.0.0.1 --port=3000
```

AcraServer listen port 9393 as default

### Switch PostgreSQL driver to `escape_bytea` (`hex` mode by default)

```
$GOPATH/bin/acraserver --db_host=127.0.0.1 --escape_bytea
```

Before PostgreSQL 9 only escape_bytea mode was present. Now `hex` mode is 
default during install.

