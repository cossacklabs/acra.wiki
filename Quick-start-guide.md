# Install dependencies
```
sudo apt-get install git golang libssl-dev
```

# Install themis
- Install dependencies: [Themis](https://www.github.com/cossacklabs/themis) cryptographic library: 

```
git clone https://github.com/cossacklabs/themis.git
cd themis
make
sudo make install
```
# Run acraproxy
Create user for acraserver
```
sudo useradd -m acraproxy
sudo su acraproxy
cd ~/
export GOPATH=`pwd`
```
Build acraproxy
```
go get github.com/cossacklabs/acra/cmd/acraproxy
```
Build keygenerator
```
go get github.com/cossacklabs/acra/cmd/acra_genkeys
```
Generate key for acraproxy
```
bin/acra_genkeys -key_name=testkey
```
Run acraproxy
```
bin/acraproxy -acra_host=127.0.0.1 -client_id=testkey -v
```
Copy acraproxy public key to client
```base64 .acrakeys/testkey.pub```

And save on acraserver side like
```echo "f5LaP+eT6UsnGOL50IJK+ojzHa0e6ezM5xhzXkC04wQ=" | base64 -d > .acrakeys/testkey.pub```

# Run acraserver
Create user for acraserver
```
sudo useradd -m acraserver
sudo su acraserver
cd ~/
export GOPATH=`pwd`
```

Build acraserver
```
go get github.com/cossacklabs/acra/cmd/acraserver
```
Build keygenerator
```
go get github.com/cossacklabs/acra/cmd/acra_genkeys
```
Generate key for acraserver
```
bin/acra_genkeys -key_name=testkey_server
```
Run acraserver
```
bin/acraserver -db_host=127.0.0.1 -db_port=5432 -v
```
Export acraserver public key to client
```base64 .acrakeys/testkey_server.pub```

And save on acraproxy side like
```echo "f5LaP+eT6UsnGOL50IJK+ojzHa0e6ezM5xhzXkC04wQ=" | base64 -d > .acrakeys/testkey_server.pub```

# Write app example

Create user for app
```
sudo useradd -m application
sudo su application
cd ~/
export GOPATH=`pwd`
```

Copy acraserver public key like above
Write own or adapt our examples to your settings
```
go get github.com/cossacklabs/acra/examples...
nano src/github.com/cossacklabs/acra/examples/golang/src/example/examples.go
or
nano src/github.com/cossacklabs/acra/examples/ruby/example.rb
or
nano src/github.com/cossacklabs/acra/examples/nodejs/examples_with_zone.js
```