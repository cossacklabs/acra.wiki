# AcraProxy

To talk to AcraServer, you will need AcraProxy running somewhere near your application, and to point database requests to it's address.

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
git clone https://ph.cossacklabs.com/diffusion/ACRA/acra.git
cd acra
go build ssproxy
```

> Note: from here on, all commands starting with 'go' are meant to be execured from 'acra' folder, in which repository code resides.

- Generate "client" proxy keypair

```
go build acra_gen_keys
./acra_gen_keys -key_name=client_name
```

Key name should be longer than 5 symbols. It is also used as identifier for [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) connection between AcraProxy and AcraServer. 

Generated keypair client_name and client_name.pub will appear in ~/.ssession (or anywhere you ask with -output=/path/to/dir argument). 

- Exchange public keys
  - You should put public key client_name.pub into corresponding folder (~/.ssession) on AcraServer. 
  - You should put AcraServer's public key called client_name_server.pub to AcraProxy's key folder (~/.ssession or anything you chose in -output).

### Launching AcraProxy

```
./acraproxy -client_id=client_name -acra_host=acra.server.host
```

AcraProxy will start listening on port 9494, and attempt to connect to AcraServer on port 9393. 

**-port**: You can change AcraProxy listening port: 

```
./acraproxy -client_id=client_name -acra_host=acra.server.host -port=5432
```

Now, if you're running AcraProxy on the same machine with your app code (but, importantly, from a different user!), you can connect to locahost:5432 from your app to have normal database experience. 

**-acra-port**: In case you're running AcraServer on a custom port: 

```
./acraproxy -client_id=client_name -acra_host=127.0.0.1 -acra_port=10000
```

**-keys-dir**: Custom key directory location: 

By default, AcraProxy tries to find keys in ~/.ssession. You can specify other location.

# AcraWriter

After you configure AcraProxy, your application can keep using your database handling code as it was before - everything will be handled by Acra now. 

To start protecting your data, you need to pick some place in your code to integrate AcraWriter or any self-made [AcraStruct](AcraStruct) encrypter. 

You can use our libraries for Python, Ruby and GoLang (**CHECK BEFORE RELEASE ADD LINKS TO REPO FOLDERS AND WIKI PAGE**) (libraries, examples), or write your own (it's rather simple, use Themis Server to validate your AcraStruct!) (**ADD ACRASTRUCT VALIDATION ON THEMIS SERVER, PROVIDE LINK HERE**). 

As right now Acra works with PostgreSQL only (subject to expand within next versions), BYTEA binary type should be used for this container. 

# Usage scenario

You can generate AcraStructs with AcraWriter anywhere across your app. Send INSERTS/UPDATES to database either through AcraProxy or directly (one of design goals was to allow workers to push sensitive data into database securely, without duplicating all the core security code). Decoupling AcraWriter from AcraProxy also allows to avoid storing AcraProxy <> AcraServer connection keys everywhere, limiting scope to a controlled environment. 

You decrypt AcraStructs by sending database requests to AcraProxy and receive responses which went through AcraServer. 

## Client-side without zones

### Writes

When you need to store sensitive data:
- before doing `INSERT`/`UPDATE` on data, you should use Acra [library]()**UPDATE WITH LINK TO REPO** for your language, encrypting sensitive data into AcraStruct with AcraServer's public key. 
- then you can proceed on doing `INSERT`/`UPDATE`, either through AcraProxy or directly. 

### Reads

Read requests are equal to regular reads, but the remote address is AcraProxy instead of your database listener. Your typical PostgreSQL connection address would look like postgresql://user:password@127.0.0.1:9494/db_name. 

> Note for **PostgreSQL**: in current layout, you don't need to use SSL when trying to connect to database. Transport protection for sensitive (e.g. decrypted) data is provided between AcraServer and AcraProxy via Secure Session link. 
> Note 2 for **PostgreSQL** and **GoLang**: if you're using Golang and lib/pg driver, you will need to turn on `disable_prepared_binary_result=yes` parameter, because Acra now works only with text responses to prepared statements.

## Client-side with zones

Zone-based encryption is best way to cryptographically compartment data coming from different sources (like different clients, different input types, etc.). It can be implemented with any granularity, based on user's choice. Cryptographically, zones are just mechanism to change AcraServer key according to some Zone ID, and map Zone private keys during decryption. In theory, you could use new key for every record, however it would introduce unwanted overhead on AcraServer's performance. 

### Writing

To write AcraStruct with zone keys, you need to generate zone keys on AcraServer, acquire Zone key and Zone ID from AcraServer, encrypt data using this key as AcraServer key in standard AcraStruct process. For key generation you can use one of two ways: 

1. On AcraServer, from Acra repository build `go build addzone` utility, and by running it you should get JSON object, looking like: 

```
{"id":"ZXCZTqQpVYhZjNivRKQ","public_key":"VUVDMgAAAC3uAABZA+q32NlL0uVYnz41VG2xy5d6tWxvOyuAajA4NDo/wkTW"}
```

By decoding base64-wrapped public key, you get binary zone key, which can be used to generate AcraStructs.

2. AcraProxy locally provides HTTP API to add zones and return public keys on `127.0.0.1:9191/getNewZone`. You can change port via -command_port argument. 

These two ways return identical results. 

### Reading

Reading happens same as without zones, however, to let AcraServer understand, which zone key it has to use, you need to structure query in such a way so that in it's answer AcraStruct is preceded by corresponding Zone ID. For example, you may want to store zone ID in preceeding column and execute query like: 

```
SELECT id, lastname, zone, data, datetime FROM table;
```

where `zone` contains ZoneID, and `data` is AcraStruct.

If you keep zone in some other place (configuration file, other table or other database storage, you need to explicitly state it in select, like: 

```
SELECT id, lastname, 'ZXCZTqQpVYhZjNivRKQ'::bytea, data, datetime FROM table;
```

It's worth noting that `::bytea` conversion is necessary for PostgreSQL to work properly.




