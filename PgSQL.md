In this release, Acra supports only PostgreSQL as a backend. This page contains all important specific configuration information you need to know. 

## Data types

Acra supports storing AcraStructs only in `bytea` column types and support 3 types of encoding binary data from postgresql: [hex](https://www.postgresql.org/docs/current/static/datatype-binary.html#AEN5755), [escape](https://www.postgresql.org/docs/current/static/datatype-binary.html#AEN5764) and `binary` (when client libraries use [extended query protocol](https://www.postgresql.org/docs/current/static/protocol-overview.html#PROTOCOL-QUERY-CONCEPTS) with [binary](https://www.postgresql.org/docs/current/static/protocol-overview.html#PROTOCOL-FORMAT-CODES) format)

## Disable SSL

Since Acra relies on ability to parse network traffic, SSL must be turned off. But don't worry: 
- between AcraProxy (your app server) and AcraServer there is strong [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) encryption
- between AcraServer and Postgres - all the data you've considered sensitive is already encrypted into AcraStructs.
- between AcraWriter and Postgres - AcraStructs too.

You may want to read more about Acra [Architecture](https://github.com/cossacklabs/acra/wiki/Architecture-and-data-flow) and [Security design](https://github.com/cossacklabs/acra/wiki/Security-design) to understand why in greater depth.

## Authentication 

Acra does not intervene into PgSQL authentication, so you can still use a login/password to authenticate the app to database. We actually encourage you to do that and add one extra layer of protection against attackers targeting your Postgres installation.

We've verified all but RADIUS authentication and found out all of them are working correctly through Acra.