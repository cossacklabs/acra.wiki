| :warning: Attention! This documentation is for Acra v0.82.0. Please visit [Cossack Labs Documentation Server: PostgreSQL notes](https://docs.cossacklabs.com/pages/pgsql/) for the latest version of this documentation page.  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# PostgreSQL notes    

Acra currently supports PostgreSQL and MySQL as backends (we are also actively working on expanding the number of supported backends for Acra). This page contains all the important specific configuration information for PostgreSQL you need to know. 

## Data types

Acra only supports storing AcraStructs in `bytea` column types and supports 3 types of binary data encoding from postgresql: [hex](https://www.postgresql.org/docs/current/static/datatype-binary.html#AEN5755), [escape](https://www.postgresql.org/docs/current/static/datatype-binary.html#AEN5764), and `binary` (when client libraries use [extended query protocol](https://www.postgresql.org/docs/current/static/protocol-overview.html#PROTOCOL-QUERY-CONCEPTS) with the [binary](https://www.postgresql.org/docs/current/static/protocol-overview.html#PROTOCOL-FORMAT-CODES) format)

## Authentication 

Acra does not intervene in the PostgreSQL authentication, so you can still use login/password for authentication between the app and the database. We actually encourage you to do that and to add one extra layer of protection against attackers that target your Postgres installation.

We've tested all the authentification methods compatible with Postgres (excluding RADIUS authentication), and found out that all of them are working correctly through Acra.     

| :warning: Another reminder! This documentation is for Acra v0.82.0. For the latest documentation, example projects, tutorials, demos, and additional materials please visit [Cossack Labs Documentation Server](https://docs.cossacklabs.com/products/acra/).  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|