| :warning: Attention! This documentation is for Acra v0.82.0. Please visit [Cossack Labs Documentation Server: Architecture and data flow](https://docs.cossacklabs.com/pages/documentation-acra/#architecture-and-data-flow) for the latest version of this documentation page.  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

## Acra components

![](https://raw.githubusercontent.com/wiki/cossacklabs/acra/Images/architecture/acra-archi-connector.png)

_Acra-based application architecture using Themis SecureSession transport encryption._

- [_AcraWriter_](https://github.com/cossacklabs/acra/wiki/AcraConnector-and-AcraWriter) — a client-side library that integrates into the app's workflow either through ORM or directly and provides the means for encryption of the sensitive data by generating AcraStructs ([Go](https://github.com/cossacklabs/acra/tree/master/acra-writer), [Python](https://github.com/cossacklabs/acra/tree/master/wrappers/python), [Ruby](https://github.com/cossacklabs/acra/tree/master/wrappers/ruby), [PHP](https://github.com/cossacklabs/acra/tree/master/wrappers/php), [Node.js](https://github.com/cossacklabs/acra/tree/master/wrappers/nodejs)).
- [_AcraConnector_](https://github.com/cossacklabs/acra/wiki/AcraConnector-and-AcraWriter) — a client-side daemon that runs under a separate user / in a separate container, and which acts as a database listener that redirects all the queries to AcraServer and, upon receiving the results, feeds it back into the app. AcraConnector is an optional component, required in systems that are using extra transport encryption layer via [Themis' Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem).
- [_AcraServer_](https://github.com/cossacklabs/acra/wiki/How-AcraServer-works) — a separate daemon that runs in an isolated environment (separate virtual machine or physical server). AcraServer is responsible for holding all the secrets required to decrypt the data and for actually decrypting this data.
- [_AcraCensor_](https://github.com/cossacklabs/acra/wiki/AcraCensor) – is a firewall-like component that sits inside AcraServer and checks every SQL query to the database.

Acra also has [AcraWebConfig](https://github.com/cossacklabs/acra/wiki/AcraWebConfig) – a lightweight HTTP web server for managing AcraServer's certain configuration options.

![](https://raw.githubusercontent.com/wiki/cossacklabs/acra/Images/architecture/acra-archi-tls.png)

_Acra-based application architecture using TLS/SSL transport encryption._


## Using Themis SecureSession

### Data flow: reading data

![](https://raw.githubusercontent.com/wiki/cossacklabs/acra/Images/architecture/acra-archi-connector-read-flow.png)

Acra's design values simplicity as much as security. Reading the data should not require much tweaking — just point the database address to AcraConnector and you're good to go:

1. The application sends database request to AcraConnector (which pretends to be a database listener) using the standard PostgreSQL/MySQL protocol.
2. AcraConnector sends that request to AcraServer using [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) (socket protection protocol).
3. AcraServer sends a request to the database using the regular PostgreSQL/MySQL protocol and receives an answer. If this request is an SQL query, AcraServer checks with [AcraCensor](https://github.com/cossacklabs/acra/wiki/AcraCensor) and blocks or allows the query to pass through depending on the AcraCensor settings.
4. If AcraServer detects the presence of AcraStruct while parsing the answer, AcraServer will attempt to decrypt it and replace AcraStruct with the resulting plaintext in the answer, adjusting the size of the answer. If decryption fails, AcraServer just forwards the answer as is (in encrypted form).
5. AcraServer returns the data to AcraConnector (with Secure Session), which in turn returns it to the application as if it had come from the database itself.

### Data flow: writing data

Writing data requires:

- Encrypting your sensitive piece of data with `create_acrastruct`, ORM, or a pre-created statement handler somewhere in your code. ([Django example](Tutorial-djangoproject), [RoR example](Tutorial-rubygems)). 
- Actually writing the data: 
  - Send the data via AcraConnector connection through AcraServer if you need a single entry point into your database.
  - Send the data directly into the database if you'd like to decouple writes from reads and have a lower quantity of sensitive secrets in this part of the code.

The beauty of Acra's design is that you don't need AcraServer and all its components to write the data. When dealing with microservice-oriented architecture, you can push writes directly to the database where it's convenient or do it through AcraServer where it's present: 

![](https://raw.githubusercontent.com/wiki/cossacklabs/acra/Images/architecture/acra-archi-connector-write-flow.png)

### Data flow with zones: reading the data

During the request, the application has to include Zone ID explicitly somewhere in the 'select' SQL query before the data that is to be decrypted.

For example, `table1` with sensitive data is in the `data` column and Zone ID is equal to `client_id` (stored in the `client` column). To make AcraServer decrypt everything properly, you need SQL statement like: `SELECT client, data FROM table1;`. You can also store the identifier elsewhere, separately from the data, and include it in a request statement, i.e.: `SELECT '00fv8gIV41'::bytea, data from table1;`, where '00fv8gIV41' is zone/client ID. 

Upon detecting ZoneID, AcraServer will use a corresponding private key to decrypt the next detected AcraStruct. AcraServer will ignore the AcraStruct if no ZoneID is detected before the arrival of AcraStruct.

### Data flow with zones: writing data

- Add a zone through Acra (either via console utility or using HTTP API through AcraConnector);
- Encrypt your sensitive piece of data with `create_acrastruct` somewhere in the code, ORM, or in the prepared statement handler using zone key + ID as an argument ([Django example](Tutorial-djangoproject), [Ruby on Rails example](Tutorial-rubygems));
- Write the result to the database (similarly to a default zone).


## Using TLS/SSL

### Data flow: reading data

![](https://raw.githubusercontent.com/wiki/cossacklabs/acra/Images/architecture/acra-archi-tls-read-flow.png)

If you rely on TLS/SSL in your system design and you are not using Zones, you might omit AcraConnector at all. Just point the database address to the AcraServer:

1. The application sends database request to AcraServer (which pretends to be a database listener) using the standard PostgreSQL/MySQL protocol over SSL.
2. AcraServer sends a request to the database using the regular PostgreSQL/MySQL protocol over SSL and receives an answer. If this request is an SQL query, AcraServer checks with AcraCensor and blocks or allows the query to pass through depending on the AcraCensor settings.
3. If AcraServer detects the presence of AcraStruct while parsing the answer, AcraServer will attempt to decrypt it and replace AcraStruct with the resulting plaintext in the answer, adjusting the size of the answer. If decryption fails, AcraServer just forwards the answer as is (in encrypted form).
4. AcraServer returns the data to the application as if it had come from the database itself.

### Data flow: writing data

Writing data is the same as in the description above:

- Encrypting your sensitive piece of data with `create_acrastruct`, ORM, or a pre-created statement handler somewhere in your code. ([Django example](Tutorial-djangoproject), [Ruby on Rails example](Tutorial-rubygems)). 
- Actually writing the data: 
  - Send the data via AcraServer if you need a single entry point into your database.
  - Send the data directly into the database if you'd like to decouple writes from reads and have a lower quantity of sensitive secrets in this part of the code.    

The beauty of Acra's design is that you don't need AcraServer and all its components to write the data. When dealing with microservice-oriented architecture, you can push writes directly to the database where it's convenient, or do it through AcraServer where it's present: 

![](https://raw.githubusercontent.com/wiki/cossacklabs/acra/Images/architecture/acra-archi-tls-write-flow.png)

| :warning: Another reminder! This documentation is for Acra v0.82.0. For the latest documentation, example projects, tutorials, demos, and additional materials please visit [Cossack Labs Documentation Server](https://docs.cossacklabs.com/products/acra/).  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|