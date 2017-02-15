In this release, Acra supports only PostgreSQL as a backend. This page contains all important specific configuration information you need to know. 

## Data types

Acra supports storing AcraStructs in two binary types: **lagovas would you please write which**. 

## SSL

Since Acra relies on ability to parse network traffic, SSL must be turned off. But don't worry: 
- between AcraProxy (your app server) and AcraServer there is strong [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) encryption
- between AcraServer and Postgres - all the data you've considered sensitive is already encrypted into AcraStructs.
- between AcraWriter and Postgres - AcraStructs too.

## Authentication 

Acra does not intervene into PgSQL authentication, so you can still use a login/password to authenticate the app to database. We actually encourage you to do that and add one extra layer of protection against attackers targeting your Postgres installation.

We've verified all but RADIUS (**lagovas, true?**) authentication and verified it to work correctly through Acra.