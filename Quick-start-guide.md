# Install dependencies
```
sudo apt-get install git golang libssl-dev
```

# Install themis
- Install dependencies: [Themis](https://www.github.com/cossacklabs/themis) 
cryptographic library: 

```
git clone https://github.com/cossacklabs/themis.git
cd themis
make
sudo make install
```

# Build keygenerator and generate keys

```
go get github.com/cossacklabs/acra/cmd/acra_genkeys
```
Generate keys for acraserver and acraproxy
```
$GOPATH/bin/acra_genkeys --client_id=someid
```
Generator will generate and place 4 keys to .acrakeys directory (you can change 
this with `--output` argument)
```
.acrakeys/someid
.acrakeys/someid.pub
.acrakeys/someid_server
.acrakeys/someid_server.pub
.acrakeys/someid_decrypt
.acrakeys/someid_decrypt.pub
``` 

Put `.acrakeys/someid` + `.acrakeys/someid_server.pub` to AcraProxy key folder; 
`.acrakeys/someid.pub` + `.acrakeys/someid_server` + `.acrakeys/someid_decrypt` to AcraServer key folder;
`.acrakeys/someid_decrypt.pub` to any folder where you AcraWriter's function can access it

**NOTE**: For `acra` to work properly, key folder has to have proper permissions as set by `acra_genkeys`:
* folder 700
* private keys 600



# AcraProxy
Create user for acraserver
```
sudo useradd -m acraproxy
sudo su acraproxy
cd ~/
export GOPATH=`pwd`
```

## Build acraproxy
```
go get github.com/cossacklabs/acra/cmd/acraproxy
```
Place `someid` and `someid_server.pub` keys to .acrakeys directory for acraproxy

## Run acraproxy
```
bin/acraproxy --acra_host=127.0.0.1 --client_id=someid -v
```

# AcraServer

Create user for acraserver
```
sudo useradd -m acraserver
sudo su acraserver
cd ~/
export GOPATH=`pwd`
```

## Build acraserver
```
go get github.com/cossacklabs/acra/cmd/acraserver
```
Place `someid.pub` and `someid_server` keys to .acrakeys directory for acraserver

## Run acraserver
```
bin/acraserver --db_host=127.0.0.1 --db_port=5432 -v
```
Turn off ssl in postgresql
```
# postgresql.conf
ssl = false
```

# Write app example

Create user for app
```
sudo useradd -m application
sudo su application
cd ~/
export GOPATH=`pwd`
```

Copy acraserver public key with suffix `_decrypt`for app.
Write own or adapt our examples to your settings
```
go get github.com/cossacklabs/acra/examples...
nano src/github.com/cossacklabs/acra/examples/golang/src/example/examples.go
or
nano src/github.com/cossacklabs/acra/examples/ruby/example.rb
or
nano src/github.com/cossacklabs/acra/examples/nodejs/examples_with_zone.js
```