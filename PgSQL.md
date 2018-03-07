Acra currently only supports PostgreSQL as backend (but we are actively working on expanding the number of supported backends for Acra). This page contains all the important specific configuration information you need to know. 

## Data types

Acra only supports storing AcraStructs in `bytea` column types and supports 3 types of binary data encoding from postgresql: [hex](https://www.postgresql.org/docs/current/static/datatype-binary.html#AEN5755), [escape](https://www.postgresql.org/docs/current/static/datatype-binary.html#AEN5764), and `binary` (when client libraries use [extended query protocol](https://www.postgresql.org/docs/current/static/protocol-overview.html#PROTOCOL-QUERY-CONCEPTS) with the [binary](https://www.postgresql.org/docs/current/static/protocol-overview.html#PROTOCOL-FORMAT-CODES) format)

## Disable SSL

Since Acra relies on the ability to parse network traffic, SSL must be turned off. But worry not, you're still protected: 
- There is a strong [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) encryption between AcraProxy (your app server) and AcraServer. 
- There is a strong encryption between AcraServer and Postgres — all the data you consider to be sensitive has already been encrypted into AcraStructs.
- And there is a strong encryption between AcraWriter and Postgres — AcraStructs are also used here.

You may want to read more about Acra's [Architecture](https://github.com/cossacklabs/acra/wiki/Architecture-and-data-flow) and [Security design](https://github.com/cossacklabs/acra/wiki/Security-design) to gain a deeper understanding of why you should disable SSL when using Acra.

## Authentication 

Acra does not intervene in the PostgreSQL authentication, so you can still use login/password for authentication between the app and the database. We actually encourage you to do that and to add one extra layer of protection against attackers that target your Postgres installation.

We've tested all the authentification methods compatible with Postgres (excluding RADIUS authentication), and found out that all of them are working correctly through Acra.