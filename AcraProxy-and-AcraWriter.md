# AcraProxy

To talk to AcraServer, you'll need AcraProxy to be running on the same host as your application, in a separate container or user, and you'll need to direct database requests to its address. AcraProxy is a (separate) service running alongside your application - it pretends to be a database listener, relays all the requests to AcraServer, receives the responses, and returns them to an app, just like a normal database listener would do.

## Why do we need a special piece of software to talk to your other piece of software?

Acra needs a trusted agent on the application's side to protect sensitive decrypted responses, provide basic channel authentication, and enforce certain behaviours.

AcraProxy acts as a local proxy that receives requests from the app and returns decrypted answers. AcraProxy provides encrypted and authenticated connection to AcraServer, which, in turn, fetches request response from the database and decrypts all the data, then returns it via a secure connection to AcraProxy. 

This enforces maximum secrecy, uses easy-to-manage authentication (pre-shared private keys), and requires minimal intervention into your code for successful implementation!

## Getting started with AcraProxy

- Install dependencies: [Themis](https://www.github.com/cossacklabs/themis) cryptographic library: 

```
git clone https://github.com/cossacklabs/themis.git
cd themis
make
sudo make install
```

- Install AcraProxy: 

```
go get github.com/cossacklabs/acra/cmd/acraproxy
```

> Note: Hereinafter all the commands starting with 'go' are meant to be executed from 'acra' folder (the folder with the repository code).

- Generate "client" proxy keypair:

```
go get github.com/cossacklabs/acra/cmd/acra_genkeys
$GOPATH/bin/acra_genkeys --client_id=client_name --acraproxy
```

Key name should be longer than 5 symbols. It is also used as an identifier for the [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) connection between AcraProxy and AcraServer. 

Generated keypair client_name and client_name.pub will appear in .acrakeys (or anywhere you ask with `--output=/path/to/dir argument`). 

- Exchange public keys
  - You should put public key client_name.pub into the corresponding folder (.acrakeys) on AcraServer. 
  - You should put AcraServer's public key called client_name_server.pub to AcraProxy's key folder (`.acrakeys` or anything you chose in `--output`).

### Launching AcraProxy

```
$GOPATH/bin/acraproxy --client_id=client_name --acra_host=acra.server.host
```
You can run with the options from config. Copy the example config (`$REPO_DIR/configs/acraproxy.conf` or from GOPATH `$GOPATH/src/github.com/cossacklabs/acra/configs/acraproxy.conf`), or it generate yourself:
```
$GOPATH/bin/acraproxy --dumpflags > acraproxy.conf
```
and run:
```
$GOPATH/bin/acraproxy --config=acraproxy.conf
```
AcraProxy will start listening on port 9494, and will attempt to connect to AcraServer on port 9393. 

**--port**: You can change AcraProxy listening port: 

```
$GOPATH/bin/acraproxy --client_id=client_name --acra_host=acra.server.host --port=5432
```
**--zonemode**: Start AcraProxy with HTTP API to add new zones by sending request to http://127.0.0.1:9191/getNewZone. In response you will receive a json file {"id": "zoneid", "public_key": "base 64 encoded zone public key"}.
```
$GOPATH/bin/acraproxy --client_id=client_name --acra_host=acra.server.host --zonemode
```
**--command_port**: You can change port for HTTP API:
```
$GOPATH/bin/acraproxy --client_id=client_name --acra_host=acra.server.host --zonemode --command_port=12345
```

If you're running AcraProxy from the same machine that contains your app code (and remember - **you must run AcraProxy from a different user!**), you can connect to locahost:5432 from your app to have a normal database experience. 

**--acra_port**: If you're running AcraServer on a custom port: 

```
$GOPATH/bin/acraproxy --client_id=client_name --acra_host=127.0.0.1 --acra_port=10000
```

**--keys_dir**: Custom key directory location: 

By default, AcraProxy is looking for keys in .acrakeys. You can specify anther location.

**--disable_user_check**: Turn off the test that checks if AcraProxy started from under a user different from the one running the app. This option was only added to simplify your tests!
 ```
$GOPATH/bin/acraproxy --client_id=client_name --acra_host=127.0.0.1 --disable_user_check
```

# AcraWriter

After you have configured AcraProxy, your application can keep using your database handling code as before - all the extra work will now be taken care of by Acra components.

AcraWriter is a library for your code that can be used anywhere within your app whenever you need to encrypt sensitive records. 

Under the hood, it is basically the [Themis](https://www.github.com/cossacklabs/themis) library that is generating AcraStructs with keys you've made available to AcraWriter.

To start protecting your data, pick a place in your code where you would like to integrate AcraWriter (or any self-made [AcraStruct](AcraStruct) encrypter). 

You can use our libraries for [Golang](https://github.com/cossacklabs/acra/tree/master/acrawriter), [Python](https://github.com/cossacklabs/acra/tree/master/wrappers/python), [Ruby](https://github.com/cossacklabs/acra/tree/master/wrappers/ruby), [PHP](https://github.com/cossacklabs/acra/tree/master/wrappers/php), [Node.js](https://github.com/cossacklabs/acra/tree/master/wrappers/nodejs). 

Or you can take a look at our examples: [Golang](https://github.com/cossacklabs/acra/tree/master/examples/golang/src), [Python](https://github.com/cossacklabs/acra/tree/master/examples/python), [Ruby](https://github.com/cossacklabs/acra/tree/master/examples/ruby), [PHP](https://github.com/cossacklabs/acra/tree/master/examples/php), [Node.js](https://github.com/cossacklabs/acra/tree/master/examples/nodejs). 

Currently, Acra only works with PostgreSQL (which is subject to expanding within the next versions) so BYTEA binary type should be used for this container. 

## Usage scenario

You can encrypt sensitive data by generating AcraStructs with AcraWriter anywhere across your app. Send INSERTS/UPDATES to the database either through AcraProxy or directly via a separate connection.

You can decrypt AcraStructs by sending database requests to AcraProxy and receive responses that went through AcraServer. 

Acra does not dictate a way of storing database requests in the database. If your code is a monolith running on one server as one service, it might make sense to point the writes into the same connections as reads, i.e. AcraProxy. 

However, if your code is a huge family of microservices, and some of them just write data, and some just read - being able to do that as you want it is essential. You can write AcraStructs generated by AcraWriter directly into the database. Thus, you don't need to carry all the AcraProxy keys with every piece of code on every machine. 

For example, we're aware of a setup where AcraStructs are sent down the Kafka stream and emerge in the database at some far point in future.

## Client-side without zones

### Writes

When you need to store some sensitive data:
- before doing `INSERT`/`UPDATE` on data, you should use AcraWriter libraries 
for your language, encrypting sensitive data into AcraStruct with AcraServer's 
public key with suffix `_storage` (`some_client_id_storage.pub`) that is different from the keypair used by 
AcraProxy for communicating with AcraServer. 
- then you can proceed with doing `INSERT`/`UPDATE`, either through AcraProxy or directly. 

### Reads

Read requests are equal to the regular reads, but the remote address is AcraProxy instead of your database listener. A typical PostgreSQL connection address would look like this: postgresql://user:password@127.0.0.1:9494/db_name. 

> Note for **PostgreSQL**: In the current layout, you don't need to use SSL when trying to connect to the database. Transport protection for sensitive (e.g. decrypted) data is provided between AcraServer and AcraProxy via Secure Session link. 

## Client-side with zones

Zone-based encryption is the best way to cryptographically compartmentalise the data coming from different sources (like different clients, different input types, etc.). It can be implemented with any granularity, according to the user's choice. Cryptographically, the zones are just a mechanism for changing AcraServer key according to the Zone ID, and for mapping Zone private keys during the decryption. In theory, you could use a new key for every record. However, it would introduce unwanted overhead on AcraServer's performance. 

### Writing

To write AcraStruct with zone keys, you need to generate zone keys on AcraServer, acquire Zone key and Zone ID from AcraServer, encrypt data using this key as AcraServer key in a standard AcraStruct process. For key generation, there are two ways you can go: 

1. Build `go build addzone` utility On AcraServer using Acra repository. When you run it, you should get JSON object that looks something like this: 

```
{"id":"DDDDDDDDQHpbUSOgYTzqCktp","public_key":"VUVDMgAAAC3yMBGsAmK/wBXZkL8iBv/C+7hqoQtSZpYoi4fZYMafkJbWe2dL"}
```

By decoding base64-wrapped public key, you get the binary zone key, which can be used for generating AcraStructs.

2. AcraProxy locally provides HTTP API to add zones and return public keys on `127.0.0.1:9191/getNewZone`. You can change the port via `--command_port` argument. 

Both approaches return identical results. 

### Reading

Reading with zones takes place in the same way as without zones. However, to let AcraServer understand, which zone key it has to use, you need to structure your query in such a way that AcraStruct is preceded by the corresponding Zone ID in its answer. For example, you may want to store the Zone ID in  the preceding column and execute the query this way: 

```
SELECT id, lastname, zone, data, datetime FROM table;
```

where `zone` contains ZoneID and `data` stands for AcraStruct.

If you keep the Zone ID in some other place (i.e. configuration file, other table or other database storage), you need to explicitly state it in select, for example: 

```
SELECT id, lastname, 'DDDDDDDDQHpbUSOgYTzqCktp'::bytea, data, datetime FROM table;
```

It's worth noting that `::bytea` conversion is necessary for PostgreSQL to work properly.




