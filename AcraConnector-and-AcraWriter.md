# AcraConnector

AcraConnector is a (separate) service running alongside your application — it pretends to be a database listener, relays all the requests to AcraServer, receives the responses, and returns them to an app, just like a normal database listener would do.

To talk to AcraServer, you'll need to run AcraConnector on the same host as your application, in a separate container or as a separate user. You'll also need to route database requests to its address.

## Why use a special piece of software to talk to your other piece of software?

Acra needs a trusted agent on the application's side to protect the sensitive decrypted responses, to provide basic channel authentication, and to enforce certain behaviours.

AcraConnector acts as a local proxy that receives requests from the app and returns decrypted answers. AcraConnector provides encrypted and authenticated connection to AcraServer, which, in turn, fetches the response to the request from the database and decrypts all the data. Afterwards, AcraServer returns the data to AcraConnector via a secure connection.

This enforces maximum secrecy, employing authentication that is easy to manage (pre-shared private keys), and requires minimal intervention into your code for successful implementation!

## Getting started with AcraConnector

### 1a. Launch using Docker (the fastest way to try AcraConnector)
> Note: Using Docker is recommended for testing purposes only. Please don't rely on Docker in real-life production settings.    
> Note: The following examples focus on using AcraConnector and AcraWriter with PostgreSQL, but Acra also supports MySQL.

Clone the Acra repository, build images and start Docker compose with PostgreSQL, AcraServer, AcraConnector, and Secure Session between them:

```
git clone https://github.com/cossacklabs/acra.git
make docker
docker-compose -f docker/docker-compose.pgsql-nossl-server-ssession-proxy.yml up
```

Okay, now the basic infrastructure is all set up, all components are connected, and keys are placed in the appropriate folder.

Now, [launch AcraConnector](https://github.com/cossacklabs/acra/wiki/AcraConnector-and-AcraWriter#launching-acra-connector).


### 1b. Manual launch

> Note: Skip this if you used the Docker method described above.

- Install dependencies: [Themis](https://www.github.com/cossacklabs/themis) cryptographic library: 

```
git clone https://github.com/cossacklabs/themis.git
cd themis
make
sudo make install
```

- Install AcraConnector:

```
go get github.com/cossacklabs/acra/cmd/acra-connector
```

> Note: Hereinafter all the commands starting with 'go' are meant to be executed from the 'acra' folder (the folder with the repository code).

- Generate the "client" proxy keypair:

```
go get github.com/cossacklabs/acra/cmd/acra-keymaker
$GOPATH/bin/acra-keymaker --client_id=client_name --acra-connector
```

The name of the key should be longer than 5 characters. It is also used as an identifier for the [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) connection between AcraConnector and AcraServer.

The generated keypair client_name and client_name.pub will appear in .acrakeys (or anywhere you ask with `--output=/path/to/dir argument`). 

- Exchange public keys
  - You should put public key client_name.pub into the corresponding folder (.acrakeys) on AcraServer. 
  - You should put AcraServer's public key (called client_name_server.pub) to AcraConnector's key folder (`.acrakeys` or anything you chose in `--output`).

### 2. Launching AcraConnector

A one-line command. Easy!

```
$GOPATH/bin/acra-connector --client_id=client_name --acra_host=acra.server.host
```

#### AcraConnector CLI reference

```
--acra_api_connection_string
  	Connection string to Acra's API like tcp://x.x.x.x:yyyy or unix:///path/to/socket
--acra_commands_port
  	Port of acra http api (default 9090)
--acra_connection_string
  	Connection string to Acra server like tcp://x.x.x.x:yyyy or unix:///path/to/socket
--acra_host
  	IP or domain to acra daemon
--acra_id
  	Expected id from AcraServer for Secure Session (default "acra_server")
--acra_port
  	Port of acra daemon (default 9393)
--client_id
  	Client id
--command_port
  	Port for acra-connector http api (default 9191)
--config
  	path to config
--connection_api_string
  	Connection string like tcp://x.x.x.x:yyyy or unix:///path/to/socket (default "tcp://127.0.0.1:9191/")
--connection_string
  	Connection string like tcp://x.x.x.x:yyyy or unix:///path/to/socket (default "tcp://127.0.0.1:9494/")
--disable_user_check
  	Disable checking that connections from app running from another user
--dumpconfig
  	dump config
--enable_http_api
  	Enable HTTP API
--keys_dir
  	Folder from which will be loaded keys (default ".acrakeys")
--logging_format
  	Logging format: plaintext, json or CEF (default "plaintext")
--no_encryption
  	Use raw transport (tcp/unix socket) between AcraServer and acra-connector/client (don't use this flag if you not connect to database with ssl/tls
--port
  	Port fo acra-connector (default 9494)
--tls
  	Use tls to encrypt transport between AcraServer and acra-connector/client
--tls_ca
  	Path to root certificate
--tls_cert
  	Path to tls client's certificate
--tls_key
  	Path to tls client's key
--tls_sni
  	Expected Server Name (SNI)
-v	Log to stderr
```

#### Changing configuration options

You can run with the options from config or you can use the CLI parameters above. 

Copy the example config (`$REPO_DIR/configs/acra-connector.conf` or from GOPATH `$GOPATH/src/github.com/cossacklabs/acra/configs/acra-connector.conf`), or generate the config yourself:
```
$GOPATH/bin/acra-connector --dumpconfig --config=<path_to_config_file>
```
and run:
```
$GOPATH/bin/acra-connector --config=acra-connector.conf
```
AcraConnector will start listening on port `9494`, and will attempt to connect to AcraServer on port `9393`.

**`--port`**:<br/>
You can change the port AcraConnector is listening on:

```
$GOPATH/bin/acra-connector --client_id=client_name --acra_host=acra.server.host --port=5432
```

**`--enable_http_api`**:<br/>
Start AcraConnector with HTTP API port opened to accept API requests for AcraWebConfig and new Zones requests by sending request to http://127.0.0.1:9191/getNewZone. With the former, you will receive a json file `{"id": "zoneid", "public_key": "base 64 encoded zone public key"}` in the response.
```
$GOPATH/bin/acra-connector --client_id=client_name --acra_host=acra.server.host --enable_http_api
```

**`--command_port`**:<br/>
You can change the port for HTTP API:
```
$GOPATH/bin/acra-connector --client_id=client_name --acra_host=acra.server.host --enable_http_api --command_port=12345
```

If you're running AcraConnector from the same machine that contains your app's code (and remember - **you must run AcraConnector from a different user!**), you can connect to `locahost:5432` from your app to have a normal database experience.

**`--acra_port`**: <br/>
If you're running AcraServer on a custom port: 

```
$GOPATH/bin/acra-connector --client_id=client_name --acra_host=127.0.0.1 --acra_port=10000
```

Or use alternative syntax for receiving Acra/API requests:
```
--connection_string
--connection_api_string
in for of tcp://x.x.x.x:yyyy or unix:///path/to/socket
```
For AcraServer, you can use:
```
--acra_connection_string
--acra_api_connection_string
in for of tcp://x.x.x.x:yyyy or unix:///path/to/socket
```

**`--keys_dir`**:<br/>
Custom key directory location: 

By default, AcraConnector is looking for keys in `.acrakeys`, but you can specify another location.

**`--disable_user_check`**: Turn off the test that checks if AcraConnector has started from under a user different from the one running the app. This option was only added to simplify your tests!
 ```
$GOPATH/bin/acra-connector --client_id=client_name --acra_host=127.0.0.1 --disable_user_check
```

**`--logging_format`**:<br/>
Change logging format to plaintext, CEF, or json. Read more about [analysing logs](https://github.com/cossacklabs/acra/wiki/Logging). 

**`--tls`**:<br/>
Set to `true` to enable using TLS between AcraConnector and AcraServer. AcraConnector requires path to keys and certificates: `tls_ca` is the path to root certificate; `tls_cert` path to the TLS server certificate, and `tls_key` is the path to the TLS server key.

**`--tls_sni`**:<br/> 
If an application the client is connecting to the database with is SSL enabled (i.e. sslmode values either allowed or required), you should define `tls_sni` as the database hostname that AcraConnector checks during TLS handshake on the connection attempt.

# AcraWriter

After you have configured AcraConnector, your application can keep using your database handling code as before — all the extra work will now be taken care of by Acra's components.

AcraWriter is a library for your code that can be used anywhere within your app whenever you need to encrypt sensitive records. 

Under the hood, it is basically the [Themis](https://www.github.com/cossacklabs/themis) library generating AcraStructs with the keys you've provided to AcraWriter.

To start protecting your data, pick a place in your code where you would like to integrate AcraWriter (or any self-made [AcraStruct](AcraStruct) encrypter). 

You can use our libraries for [Golang](https://github.com/cossacklabs/acra/tree/master/acra-writer), [Python](https://github.com/cossacklabs/acra/tree/master/wrappers/python), [Ruby](https://github.com/cossacklabs/acra/tree/master/wrappers/ruby), [PHP](https://github.com/cossacklabs/acra/tree/master/wrappers/php), [Node.js](https://github.com/cossacklabs/acra/tree/master/wrappers/nodejs).

Or you can take a look at our examples: [Golang](https://github.com/cossacklabs/acra/tree/master/examples/golang/src), [Python](https://github.com/cossacklabs/acra/tree/master/examples/python), [Ruby](https://github.com/cossacklabs/acra/tree/master/examples/ruby), [PHP](https://github.com/cossacklabs/acra/tree/master/examples/php), [Node.js](https://github.com/cossacklabs/acra/tree/master/examples/nodejs). 

If you plan to use Acra with: 
- PostgreSQL — use BYTEA binary type;
- MySQL — use mysql binary type. 

## Usage scenario

You can encrypt the sensitive data by generating AcraStructs with AcraWriter anywhere across your app. Send INSERTS/UPDATES to the database either through AcraConnector or directly via a separate connection.

You can decrypt AcraStructs by sending database requests to AcraConnector and receive responses that went through AcraServer.

Acra does not dictate a way of storing database requests in the database. If your code is a monolith running on one server as one service, it might make sense to point the writes into the same connections as reads, i.e. AcraConnector.

However, if your code is a huge family of microservices where some of them just write data and some just read it, it is essential to be able to do it the way you want it. You can write AcraStructs generated by AcraWriter directly into the database. So you don't need to carry all the AcraConnector keys with every piece of code on every machine.

For example, we're aware of a setup where AcraStructs are sent down the Kafka stream and emerge in the database at some further point in the future.

## Client-side without zones for PostgreSQL

### Writes

When you need to store some sensitive data:
- before doing `INSERT`/`UPDATE` on data, you should use AcraWriter libraries 
specific to your language, encrypting sensitive data into AcraStruct with AcraServer's 
public key with suffix `_storage` (`some_client_id_storage.pub`) that is different from the keypair used by 
AcraConnector for communicating with AcraServer.
- then you can proceed with doing `INSERT`/`UPDATE`, either through AcraConnector or directly.

### Reads

Read requests are the same as the regular reads, but their remote address is AcraConnector instead of your database listener. A typical PostgreSQL connection address would look like this: `postgresql://user:password@127.0.0.1:9494/db_name`.

> Note for **PostgreSQL**: In the current layout, you aren't required to use SSL when trying to connect to the database. Transport protection for sensitive (decrypted) data is provided between AcraServer and AcraConnector via [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem). However, you can setup using SSL connection, too.

## Client-side with zones for PostgreSQL

Zone-based encryption is the best way to cryptographically compartmentalise the data that comes from different sources, following the user's choice. Cryptographically, the Zones are a mechanism for modifying the AcraServer key according to the Zone ID and for mapping Zone's private keys during the decryption. In theory, you could use a new key for every record. However, it would introduce an unwanted overhead on AcraServer's performance. 

### Writing

To write AcraStruct with Zone keys, you need to:
* generate the Zone keys on AcraServer,
* acquire Zone key and Zone ID from AcraServer,
* encrypt data using this key as AcraServer key in a standard AcraStruct process. 

There are two ways you can generate the keys: 

1. First, please specify ACRA_MASTER_KEY:
```
export ACRA_MASTER_KEY=$(echo -n "My_Very_Long_Key_Phrase_ge_32_chars" | base64)
```

2. Then build AcraAddZone utility in AcraServer from Acra repository:

```
go build acra-addzone
./acra-addzone
``` 
When you run it, you should get JSON object that looks something like this: 

```
{"id":"DDDDDDDDQHpbUSOgYTzqCktp","public_key":"VUVDMgAAAC3yMBGsAmK/wBXZkL8iBv/C+7hqoQtSZpYoi4fZYMafkJbWe2dL"}
```

By decoding base64-wrapped public key, you get the binary Zone key, which can be used for generating AcraStructs.

3. AcraConnector locally provides HTTP API to add Zones and return public keys on `127.0.0.1:9191/getNewZone`. You can change the port via `--command_port` argument.

Both approaches provide identical results. 

### Reading

Reading with Zones takes place just as it does without Zones. However, to point AcraServer to the exact Zone key, it has to use, you need to structure your query in such a way that AcraStruct is preceded by the corresponding Zone ID in its answer. For example, you may want to store the Zone ID in the preceding column and execute the query in the following way: 

```
SELECT id, lastname, zone, data, datetime FROM table;
```

where `zone` contains ZoneID and `data` stands for AcraStruct.

If you keep the Zone ID in some other place (i.e. configuration file, other table, or other database storage), you need to explicitly state it in the select, for example: 

```
SELECT id, lastname, 'DDDDDDDDQHpbUSOgYTzqCktp'::bytea, data, datetime FROM table;
```

> Note: It's worth mentioning that `::bytea` conversion is necessary for PostgreSQL to work properly.




