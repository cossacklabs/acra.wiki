# Getting started

Get acquainted with the [documentation](https://www.github.com/cossacklabs/acra/wiki) to get going. There are some concepts you'd like to understand before proceeding even through this quick start guide.

Especially, take a look at [Architecture](Architecture-and-data-flow) once again.

- AcraServer and it's dependencies should stay on separate server / virtual machine. 
- AcraProxy can run in container or in separate user on the same machine as main application. 

# Install AcraServer

For each of the components, you will need the same set of dependencies.

## Install dependencies

```
sudo apt-get install git golang libssl-dev make build-essential
```

and set up your `$GOPATH` to somewhere where you will store the code.

## Install [Themis](https://www.github.com/cossacklabs/themis) 

```
git clone https://github.com/cossacklabs/themis.git
cd themis
make
sudo make install
```

## Build keygenerator and generate keys

```
go get github.com/cossacklabs/acra/cmd/acra_genkeys
```

Generate keys for AcraServer and AcraProxy:

```
$GOPATH/bin/acra_genkeys --client_id=someid
```

Run this on AcraServer to make sure that private keys for Acra never were outside of it.

Generator will generate and place 4 keys to .acrakeys directory (you can change 
this with `--output` argument):

```
.acrakeys/someid
.acrakeys/someid.pub
.acrakeys/someid_server
.acrakeys/someid_server.pub
.acrakeys/someid_storage
.acrakeys/someid_storage.pub
``` 

Put `.acrakeys/someid` + `.acrakeys/someid_server.pub` to AcraProxy key folder; 
`.acrakeys/someid.pub` + `.acrakeys/someid_server` + `.acrakeys/someid_storage` to AcraServer key folder;
`.acrakeys/someid_storage.pub` to any folder where you AcraWriter's function can access it

**NOTE**: For `acra` to work properly, key folder has to have proper permissions as set by `acra_genkeys`:
* folder 700
* private keys 600

## Create environment for AcraServer

On a separate machine, create user for AcraServer:
```
sudo useradd -m acraserver
sudo su acraserver
cd ~/
export GOPATH=`pwd`
```

## Build AcraServer
```
go get github.com/cossacklabs/acra/cmd/acraserver
```
Place `someid.pub`, `someid_storage` and `someid_server` keys to .acrakeys directory for acraserver

Finally, you can run AcraServer now. 

## Running AcraServer

Turn off SSL in PostgreSQL
```
# postgresql.conf
ssl = false
```

## Launching AcraServer

> Warning. Syntax is subject to change in nearest version: right now it replicates first production prototype. If you bind anything to this syntax, mind of possible changes in nearest future.

> Warning. AcraServer works only when ssl=false in postgresql.conf

```
$GOPATH/bin/acraserver --db_host=127.0.0.1 
```

> You can complement command above with `--db_port=5432 -v` to adjust listener port and add logs to quickly get going. For all CLI parameters, please refer to corresponding section in [How AcraServer works](https://github.com/cossacklabs/acra/wiki/How-AcraServer-works#acraserver-cli-reference).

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

### Logging

```
$GOPATH/bin/acraserver --db_host=127.0.0.1 -v
```

### Explicit server_id

```
$GOPATH/bin/acraserver --db_host=127.0.0.1 --server_id=some_name
```

It is used as an identifier for Secure Session between AcraProxy and AcraServer, can be used to check the correctness of AcraProxy setup.

### Listen on custom port

```
$GOPATH/bin/acraserver --db_host=127.0.0.1 --port=3000
```

AcraServer listen port 9393 as default

### Switch PostgreSQL driver to `escape_bytea` (`hex` mode by default)

```
$GOPATH/bin/acraserver --db_host=127.0.0.1 --escape_bytea
```

Before PostgreSQL 9 only `escape_bytea` mode was present. Now `hex` mode is 
default during install.

### Additional features: 

* [Launching AcraServer in zone-aware mode](https://github.com/cossacklabs/acra/wiki/Zones#running-acraserver-in-zone-mode)
* [Controlling AcraServer behavior with poison records](https://github.com/cossacklabs/acra/wiki/Poison-records#controlling-acraserver-behavior-with-poison-records)

# AcraProxy

Create user for AcraProxy
```
sudo useradd -m acraproxy
sudo su acraproxy
cd ~/
export GOPATH=`pwd`
```

## Build AcraProxy
```
go get github.com/cossacklabs/acra/cmd/acraproxy
```
Place `someid` and `someid_server.pub` keys to .acrakeys directory for acraproxy

## Running AcraProxy
```
bin/acraproxy --acra_host=127.0.0.1 --client_id=someid -v
```

AcraProxy is now listening on localhost port **9494**. 

# Write an app with AcraWriter

Read a bit about AcraWriter [here](https://github.com/cossacklabs/acra/wiki/AcraProxy-and-AcraWriter#acrawriter). 

Create user for app
```
sudo useradd -m application
sudo su application
cd ~/
export GOPATH=`pwd`
```

Copy AcraServer public key with suffix `_storage`for app.
Write own or adapt our examples to your settings.

```
go get github.com/cossacklabs/acra/examples...
nano src/github.com/cossacklabs/acra/examples/golang/src/example/examples.go
or
nano src/github.com/cossacklabs/acra/examples/ruby/example.rb
or
nano src/github.com/cossacklabs/acra/examples/nodejs/examples_with_zone.js
```