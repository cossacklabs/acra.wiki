# AcraProxy

To talk to AcraServer, you will need AcraProxy running somewhere near your application, and to point database requests to it's address. AcraProxy is a service that sits near your application, pretends to be database listener service, relays all requests to AcraServer, receives all responses and provides them to an app, just like a normal database listener would do.

## Why do we need a special piece of software to talk to your other piece of software?

AcraProxy acts as local proxy, receiving requests from app and delivering it decrypted answers. AcraProxy provides encrypted and authenticated connection to AcraServer, which, in turn, fetches request response from database and decrypts all the data, then returns it via secure connection to AcraProxy. 

This was, maximum secrecy is enforced, easy-to-manage authentication (pre-shared private keys) is used against highly protected Source of Trust... and it requires minimal intervention with your code!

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

> Note: from here on, all commands starting with 'go' are meant to be execured from 'acra' folder, in which repository code resides.

- Generate "client" proxy keypair

```
go get github.com/cossacklabs/acra/cmd/acra_genkeys
$GOPATH/bin/acra_genkeys --client_id=client_name --acraproxy
```

Key name should be longer than 5 symbols. It is also used as identifier for [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) connection between AcraProxy and AcraServer. 

Generated keypair client_name and client_name.pub will appear in .acrakeys (or anywhere you ask with `--output=/path/to/dir argument`). 

- Exchange public keys
  - You should put public key client_name.pub into corresponding folder (.acrakeys) on AcraServer. 
  - You should put AcraServer's public key called client_name_server.pub to AcraProxy's key folder (`.acrakeys` or anything you chose in `--output`).

### Launching AcraProxy

```
$GOPATH/bin/acraproxy --client_id=client_name --acra_host=acra.server.host
```
Also you can run with options from config. You can copy example config (`$REPO_DIR/configs/acraproxy.conf` or from GOPATH `$GOPATH/src/github.com/cossacklabs/acra/configs/acraproxy.conf`) or generate yourself
```
$GOPATH/bin/acraproxy --dumpflags > acraproxy.conf
```
and run
```
$GOPATH/bin/acraproxy --config=acraproxy.conf
```
AcraProxy will start listening on port 9494, and attempt to connect to AcraServer on port 9393. 

**--port**: You can change AcraProxy listening port: 

```
$GOPATH/bin/acraproxy --client_id=client_name --acra_host=acra.server.host --port=5432
```
**--zonemode**: start acraproxy with http api for adding new zones by sending request on http://127.0.0.1:9191/getNewZone. In response will be json {"id": "zoneid", "public_key": "base 64 encoded zone public key"}
```
$GOPATH/bin/acraproxy --client_id=client_name --acra_host=acra.server.host --zonemode
```
**--command_port**: You can change port for http api
```
$GOPATH/bin/acraproxy --client_id=client_name --acra_host=acra.server.host --zonemode --command_port=12345
```

Now, if you're running AcraProxy on the same machine with your app code (but, importantly, from a different user!), you can connect to locahost:5432 from your app to have normal database experience. 

**--acra_port**: In case you're running AcraServer on a custom port: 

```
$GOPATH/bin/acraproxy --client_id=client_name --acra_host=127.0.0.1 --acra_port=10000
```

**--keys_dir**: Custom key directory location: 

By default, AcraProxy tries to find keys in .acrakeys. You can specify other location.

**--disable_user_check**: Turn off check that acraproxy started from another user than app. This option was added only to simplify tests!
 ```
$GOPATH/bin/acraproxy --client_id=client_name --acra_host=127.0.0.1 --disable_user_check
```

# AcraWriter

After you configure AcraProxy, your application can keep using your database handling code as it was before - everything will be handled by Acra now. AcraWriter is no magic: it's actually a library for your code, to be used within your app anywhere you find comfortable. 

Under the hood, it's [Themis](https://www.github.com/cossacklabs/themis) library, generating AcraStructs with keys you've made availble to AcraWriter.

To start protecting your data, you need to pick some place in your code to integrate AcraWriter or any self-made [AcraStruct](AcraStruct) encrypter. 

You can use our libraries for [Golang](https://github.com/cossacklabs/acra/tree/master/acrawriter), [Python](https://github.com/cossacklabs/acra/tree/master/wrappers/python), [Ruby](https://github.com/cossacklabs/acra/tree/master/wrappers/ruby), [PHP](https://github.com/cossacklabs/acra/tree/master/wrappers/php), [Node.js](https://github.com/cossacklabs/acra/tree/master/wrappers/nodejs). 

Or you can look on our examples [Golang](https://github.com/cossacklabs/acra/tree/master/examples/golang/src), [Python](https://github.com/cossacklabs/acra/tree/master/examples/python), [Ruby](https://github.com/cossacklabs/acra/tree/master/examples/ruby), [PHP](https://github.com/cossacklabs/acra/tree/master/examples/php), [Node.js](https://github.com/cossacklabs/acra/tree/master/examples/nodejs). 

As right now Acra works with PostgreSQL only (subject to expand within next versions), BYTEA binary type should be used for this container. 

## Usage scenario

You can generate AcraStructs with AcraWriter anywhere across your app. Send INSERTS/UPDATES to database either through AcraProxy or directly (one of design goals was to allow workers to push sensitive data into database securely, without duplicating all the core security code). Decoupling AcraWriter from AcraProxy also allows to avoid storing AcraProxy <> AcraServer connection keys everywhere, limiting scope to a controlled environment. 

You decrypt AcraStructs by sending database requests to AcraProxy and receive responses which went through AcraServer. 

## Sending your writes to database

AcraWriter is just a snippet of code, which you integrate into your application, generating encrypted structures. 

Acra does not dictate a way to store these in a database. If your code is a monolith, running on one server as one service, it might make sense pointing the writes into the same connections as reads, e.g. AcraProxy. 

However, if your code is a huge family of microservices, and some of them just write data, and some just read - being able to do that as you want is essential. You can write AcraStructs generated by AcraWriter directly into the database, thus you don't need to carry all the AcraProxy keys with every piece of code on every machine. 

For example, we're aware of a setup where AcraStructs are sent down the Kafka stream and emerge in the database at some far point in future.

## Client-side without zones

### Writes

When you need to store sensitive data:
- before doing `INSERT`/`UPDATE` on data, you should use AcraWriter libraries 
for your language, encrypting sensitive data into AcraStruct with AcraServer's 
public key with suffix `_storage` (`some_client_id_storage.pub`) that is different from keypair used by 
AcraProxy for communicating with AcraServer. 
- then you can proceed on doing `INSERT`/`UPDATE`, either through AcraProxy or directly. 

### Reads

Read requests are equal to regular reads, but the remote address is AcraProxy instead of your database listener. Your typical PostgreSQL connection address would look like postgresql://user:password@127.0.0.1:9494/db_name. 

> Note for **PostgreSQL**: in current layout, you don't need to use SSL when trying to connect to database. Transport protection for sensitive (e.g. decrypted) data is provided between AcraServer and AcraProxy via Secure Session link. 

## Client-side with zones

Zone-based encryption is best way to cryptographically compartment data coming from different sources (like different clients, different input types, etc.). It can be implemented with any granularity, based on user's choice. Cryptographically, zones are just mechanism to change AcraServer key according to some Zone ID, and map Zone private keys during decryption. In theory, you could use new key for every record, however it would introduce unwanted overhead on AcraServer's performance. 

### Writing

To write AcraStruct with zone keys, you need to generate zone keys on AcraServer, acquire Zone key and Zone ID from AcraServer, encrypt data using this key as AcraServer key in standard AcraStruct process. For key generation you can use one of two ways: 

1. On AcraServer, from Acra repository build `go build addzone` utility, and by running it you should get JSON object, looking like: 

```
{"id":"DDDDDDDDQHpbUSOgYTzqCktp","public_key":"VUVDMgAAAC3yMBGsAmK/wBXZkL8iBv/C+7hqoQtSZpYoi4fZYMafkJbWe2dL"}
```

By decoding base64-wrapped public key, you get binary zone key, which can be used to generate AcraStructs.

2. AcraProxy locally provides HTTP API to add zones and return public keys on `127.0.0.1:9191/getNewZone`. You can change port via `--command_port` argument. 

These two ways return identical results. 

### Reading

Reading happens same as without zones, however, to let AcraServer understand, which zone key it has to use, you need to structure query in such a way so that in it's answer AcraStruct is preceded by corresponding Zone ID. For example, you may want to store zone ID in preceeding column and execute query like: 

```
SELECT id, lastname, zone, data, datetime FROM table;
```

where `zone` contains ZoneID, and `data` is AcraStruct.

If you keep zone in some other place (configuration file, other table or other database storage, you need to explicitly state it in select, like: 

```
SELECT id, lastname, 'DDDDDDDDQHpbUSOgYTzqCktp'::bytea, data, datetime FROM table;
```

It's worth noting that `::bytea` conversion is necessary for PostgreSQL to work properly.




