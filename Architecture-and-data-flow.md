## Acra components

![](Images/acra-entities.png)

- _AcraServer_ - separate daemon, ran in an isolated environment (separate virtual machine or physical server), responsible for holding all the secrets required to decrypt the data, and actually decrypting this data. 
- _AcraWriter_ - client-side library, which integrates into app flow either through ORM or directly, and provides means to encrypt sensitive data via generating AcraStructs ([Golang](https://github.com/cossacklabs/acra/tree/master/acrawriter), [Python](https://github.com/cossacklabs/acra/tree/master/wrappers/python), [Ruby](https://github.com/cossacklabs/acra/tree/master/wrappers/ruby), [PHP](https://github.com/cossacklabs/acra/tree/master/wrappers/php), [Node.js](https://github.com/cossacklabs/acra/tree/master/wrappers/nodejs))
- _AcraProxy_ - client-side daemon, running in a separate user / separate container, which acts as a database listener, redirecting all queries to AcraServer and, upon receiving results, feeding it back to the app. 


## Data flow: reading data

![](Images/acra-data-flow.png)

Acra design values simplicity as much as security. Reading data should not require a lot of modifications, just point the database address to AcraProxy and you're good to go:

1. Application sends database request to AcraProxy, which pretends to be database listener, using standard PostgreSQL protocol. 
2. AcraProxy sends that request to AcraServer using [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) (socket protection protocol). 
3. AcraServer sends a request to the database using regular PostgreSQL protocol, receives an answer. 
4. If AcraServer, while parsing the answer, detects the presence of AcraStruct, AcraServer attempts to decrypt it and replace AcraStruct with plaintext result in the answer, adjusting answer's size. If decryption fails, AcraServer just forwards an answer as it is.
5. AcraServer returns data to AcraProxy, which in turn returns them to an application as if they'd come from the database itself.

## Data flow: writing data

Writing data requires:

- Encrypting your sensitive piece of data with `create_acrastruct` somewhere in your code, ORM, or prepared statement handler. ([Django example](Tutorial-djangoproject)], [[RoR example](Tutorial-rubygems)]). 
- Actually writing the data: 
  - Send it via AcraProxy connection through AcraServer if you need single entry point into your database.
  - Directly into the database if you'd like to decouple writes from reads and have less sensitive secrets in this part of code.

The beauty of Acra's design is that you don't need AcraServer and all the components to write the data. So, in case of microservice-oriented architecture, you can push writes directly to database where it's convenient, or thru AcraServer where it's present: 

![](Images/acra-entities-with-extra-writer.png)

## Data flow with zones: reading data

- During request, application has to include Zone ID explicitly somewhere in the request. 

For example, let's take `table1` with sensitive data in column `data`, and Zone ID is equal to `client_id`, which is stored in column `client`. Then, to make AcraServer decrypt everything properly, you need SQL statement like: `SELECT client, data FROM table1;`. You can also store identifier somewhere else, apart from the data, and just include it in a request statement, like: `SELECT '00fv8gIV41'::bytea, data from table1;`, where '00fv8gIV41' is zone/client ID. 

Upon detecting ZoneID, AcraServer will use a private key corresponding to it to decrypt next detected AcraStruct. AcraServer will ignore the AcraStruct if no Zone ID will be detected before the AcraStruct.

## Data flow with zones: writing data

- Add zone through Acra (either via console utility or HTTP API through AcraProxy)
- Encrypting your sensitive piece of data with `create_acrastruct` somewhere in your code, ORM, or prepared statement handler. ([Django example](Tutorial-djangoproject)], [[RoR example](Tutorial-rubygems)]), using zone key + id as an argument.
- Write result to database in a fashion similar to the case with default zone.