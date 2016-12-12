![](Images/generalarch.png)

**Acra components**

- _AcraServer_ - separate daemon, ran in isolated environment (separate container / virtual machine), responsible for holding all the secrets required to decrypt the data, and actually decrypting this data. 
- _AcraWriter_ - client-side library, which integrates into app flow either through ORM or directly, and provides means to generate AcraStructs ([Golang](https://github.com/cossacklabs/acra/tree/master/acrawriter), [Python](https://github.com/cossacklabs/acra/tree/master/wrappers/python), [Ruby](https://github.com/cossacklabs/acra/tree/master/wrappers/ruby), [PHP](https://github.com/cossacklabs/acra/tree/master/wrappers/php), [Node.js](https://github.com/cossacklabs/acra/tree/master/wrappers/nodejs))
- _AcraProxy_ - client-side daemon, running in a separate user / separate container, which pretends to be legitimate database listener, redirecting all queries to AcraServer and, upon receiving results, feeding it back to the app. 

## Data flow: reading data

Reading data does not require a lot of modifications, just point the database address to AcraProxy and you're good to go:

1. Application sends database request to AcraProxy, which pretends to be database listener. 
2. AcraProxy sends that request to AcraServer via Secure Session (socket protection protocol). 
3. AcraServer sends a request to the database, receives an answer. 
4. If AcraServer, while parsing the answer, notices the presence of AcraStruct, AcraServer attempts to decrypt it and replace AcraStruct with plaintext result in the answer, adjusting answer's size. If decryption fails, AcraServer just forwards an answer as is.
5. AcraServer returns data to AcraProxy, which returns them to an application, as if they'd come from the database itself.

## Data flow: writing data

Writing data requires:

- Adding custom encryption function `functionname?` wrapping sensitive field either to prepared statement, ORM or straight into database write function ([[Django example | Add-Acra-to-djangoproject]], [[RoR example | Add-Acra-To-rubygems]]). 
- Actually write the data via: 
  - AcraServer if you need single entry point into your database
  - Directly into database if you'd like to decouple writes and (lesser amount of) secrets required for writes from reads, which require storing a local service and sensitive keys. 

The beauty of Acra's design is that you don't need AcraServer and all the components to write the data. So, in case of microservice-right architecture, you could push writes directly to database where it's convenient, or thru AcraServer where it's present.

## Data flow with zones: reading data

- During request, application has to include Zone ID explicitly somewhere in the request. 

For example, let's take `table1` with sensitive data in column `data`, and zone id is equal to client_id, which is stored in column `client`. Then, to make AcraServer decrypt everything properly, you need SQL statement like: `SELECT client, data FROM table1;`. You can also store identifier somewhere else, apart from the data, and just include it in a request statement, like: `SELECT '00fv8gIV41'::bytea, data from table1;`, where '00fv8gIV41' is zone/client ID. 

AcraServer uses last zone before data chunk. 

AcraServer will ignore the AcraStruct if no Zone ID will be detected before the AcraStruct.

## Data flow with zones: writing data

- Add zone through Acra (either via console utility or HTTP API through AcraProxy) 
- Add custom encryption function `functionname?` wrapping sensitive field either to prepared statement, ORM or straight into database write function, using zone key + id as an argument
- Write result to database in a standard fashion