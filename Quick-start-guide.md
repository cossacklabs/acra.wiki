# Getting started

We recommend starting with reading the [documentation](https://www.github.com/cossacklabs/acra/wiki). There are some fundamental concepts that we highly advise you to understand before proceeding even with this quick start guide.

Please please pay attention to the [Architecture](Architecture-and-data-flow).

- AcraServer and its dependencies should stay on a separate server / virtual machine. 
- AcraProxy can run in a container or under a separate user on the same machine as the main application. 

# Install AcraServer

For each component, you will need the same set of dependencies.

## Installing dependencies

Install the dependencies for Acra:
```
sudo apt-get install git golang libssl-dev make build-essential
```

Set up your `$GOPATH` tp some place where you will store the code.

## Install [Themis](https://www.github.com/cossacklabs/themis) 

```
git clone https://github.com/cossacklabs/themis.git
cd themis
make
sudo make install
```

## Build the key generator and generate keys

```
go get github.com/cossacklabs/acra/cmd/acra_genkeys
```

Then generate the [keys](https://github.com/cossacklabs/acra/wiki/Keymanagement#generating-acraserver--acraproxy-transport-keys) and distribute them across the infrastructure.

## Set up the environment for AcraServer

On a separate machine, create a user for AcraServer:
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
Place `someid.pub`, `someid_storage` and `someid_server` keys to .acrakeys directory for AcraServer.
Now you can finally run AcraServer. 

## Running AcraServer

Turn off SSL in PostgreSQL:
```
# postgresql.conf
ssl = false
```

## Launching AcraServer

> Warning. The syntax is subject to change in the nearest version. It currently follows the first production prototype. If you bind anything to this syntax, remember about the possible changes in nearest future.

> Warning. AcraServer only works with ssl=false in postgresql.conf

```
$GOPATH/bin/acraserver --db_host=127.0.0.1 
```

> You can complement the command above with `--db_port=5432 -v` to adjust the listener port and add logs to get going quickly. For all the available CLI parameters, please refer to the corresponding section in [How AcraServer works](https://github.com/cossacklabs/acra/wiki/How-AcraServer-works#acraserver-cli-reference).

You can also run with the options from config. You can copy the example config 
(`$REPO_DIR/configs/acraserver.conf` or from GOPATH 
`$GOPATH/src/github.com/cossacklabs/acra/configs/acraserver.conf`) or generate it yourself:

```
$GOPATH/bin/acraserver --dumpconfig --config=acraserver.conf
```
Also run:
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

It is used as an identifier for Secure Session between AcraProxy and AcraServer and can also be used for checking the correctness of AcraProxy's setup.

### Listen on a custom port:

```
$GOPATH/bin/acraserver --db_host=127.0.0.1 --port=3000
```

AcraServer listens to port 9393 by default.

### Switch PostgreSQL driver to `escape_bytea` (`hex` mode by default)

```
$GOPATH/bin/acraserver --db_host=127.0.0.1 --escape_bytea
```

Before PostgreSQL 9, only `escape_bytea` mode was present. Now the `hex` mode is present by default during install.

### Additional features: 

* [Launching AcraServer in a Zone-aware mode](https://github.com/cossacklabs/acra/wiki/Zones#running-acraserver-in-zone-mode)
* [Controlling AcraServer behaviour with poison records](https://github.com/cossacklabs/acra/wiki/Intrusion detection#controlling-acraserver-behavior-with-poison-records)

# AcraProxy

Create a user for AcraProxy:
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
Put `someid` and `someid_server.pub` keys into .acrakeys directory for AcraProxy.

## Running AcraProxy
```
bin/acraproxy --acra_host=127.0.0.1 --client_id=someid -v
```

AcraProxy is now listening on the localhost port **9494**. 

# Write an app with AcraWriter

Read the introductory info about AcraWriter [here](https://github.com/cossacklabs/acra/wiki/AcraProxy-and-AcraWriter#acrawriter). 

Create a user for the app:
```
sudo useradd -m application
sudo su application
cd ~/
export GOPATH=`pwd`
```

Copy AcraServer's public key with suffix `_storage` for the app.
Write your own or adapt our examples to your settings.

```
go get github.com/cossacklabs/acra/examples...
nano src/github.com/cossacklabs/acra/examples/golang/src/example/examples.go
or
nano src/github.com/cossacklabs/acra/examples/ruby/example.rb
or
nano src/github.com/cossacklabs/acra/examples/nodejs/examples_with_zone.js
```