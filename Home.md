# What is Acra?

Acra is a database protection suite, built with certain special features:
- several layers of access compartmentation to secrets to enforce better security and detect malicious behavior early.
- special architecture, which enforces high level of usability for developers and security for the data their apps accumulate.
- a one-point-of-trust, which ensures minimal attack surface, ability to inspect all traffic that touches attack surface and consistent risk management.

Acra provides you with two components with distinct security roles: 
- one (_AcraServer_) sits between your application and database, listens silently to all traffic coming from database, and, in correct conditions, decrypts payload.
- the other (_AcraWriter_) encrypts the data in a fashion, which is decryptable only by AcraServer.
- there also is a helper role (_AcraProxy_), which helps integrate AcraServer connection into the app in the most user-friendly fashion, while preserving necessary level of security.

One of the key design goals was to ensure that engineering behind security guarantees is compatible with modern software development and reliability engineering practices: 
- with typical division between application and database
- with arbitrary number of application hosts, consumer microservices and database nodes
- high level of abstraction in database consumption patterns in app code. 

Security design goals are rather simple (guarantees are explored further in Security design): 
- No amount of leaked data and secrets outside AcraServer would be sufficient to decrypt data stolen from the database. This should be achieved by cryptography rather than general system design. 
- Sometimes, well-behaved and trusted client, which is supposed to receive decrypted responses from AcraServer, might become compromised. Any alternation of app's data consumption in un-authorized manner should be noticed, reported and prevented: 
   - Acra provides a number of alarm triggers to detect potentially suspicious request behavior from application. They are configurable to create unique sets of detection rules, specific to your workflow and your app.
   - Acra provides a number of panic scripts, which either shut down decryption, shut down db connection, or provide other threat isolation methods.
   - These features are controlled programmatically and are built for modern automated environments.

## Getting started with Acra

Installing Acra is fairly simple. While in future most of these actions might be covered by package installer, early adopters will need to explore this by hand, like our fathers did when conquered new continents. 

Prerequisites: 
- You have an application, written in either Ruby, Python, PHP, Node.js or GoLang, that runs on Linux machine. 
- It talks to PostgreSQL database via some language-specific framework. **Use non-SSL mode for Acra, Acra will provide much more security for Acra-encrypted records and comparable security for non-Acra-encrypted**. 
- You have Themis installed, and language wrapper for your language. Also, you have Themis' dependencies,  `libssl-dev` package installed, and `libcrypto.so` available in $PATH.

**Quick start** ([read command reference for quick start here](https://github.com/cossacklabs/acra/wiki/Quick-start-guide)]:
- [Download and build Acra](https://github.com/cossacklabs/acra/wiki/Quick-start-guide)
- [Generate keypair](https://github.com/cossacklabs/acra/wiki/Quick-start-guide#build-keygenerator-and-generate-keys), which will identify this AcraProxy, using `acra_genkeys` utility, specifying some <client_id> AcraServer will know this AcraProxy instance by.
- Deploy [AcraProxy](https://github.com/cossacklabs/acra/wiki/AcraProxy-and-AcraWriter):
  - Add another system user on the machine that runs your application, for AcraProxy.
  - Deploy AcraProxy binaries to run from that user.
  - [Distribute the keys](https://github.com/cossacklabs/acra/wiki/Quick-start-guide#build-keygenerator-and-generate-keys): place generated keys by `acra_genkeys` `client_id`, `client_id_server.pub` and `client_id_storage.pub` to corresponding .acrakeys folder. 
  - Run AcraProxy as a service from this user. 
  - Point database functions in your applications to talk to `localhost:9494` (default port) or any other port you've chosen when running.
- [Deploy AcraServer](https://github.com/cossacklabs/acra/wiki/Quick-start-guide#install-acraserver) to a separate machine: 
  - Place generated keys by `acra_genkeys` `client_id.pub`, `client_storage` and `client_id_server` to .acrakeys folder
  - Copy AcraServer public key / Zone key to `.acrakeys` folder of: 
    - AcraProxy's user folder
    - Any user that runs AcraWriter code.
- Integrate AcraWriter: 
  - Make `client_id_storage.pub` accessible to AcraWriter code. 
  - Integrate AcraWriter by carefully looking at [examples](https://github.com/cossacklabs/acra/tree/master/examples) and using either AcraProxy (if available on this machine) or direct database connection.
- Testing everything: 
  1. Connect AcraProxy to AcraServer, send regular request to your database through AcraProxy. _Result_: If you see the answer, AcraProxy and AcraWriter are able to connect and forward signals back'n'forth, which means that network and keys are fine.
  2. Upon integrating AcraWriter into your code, try to generate a AcraStruct from some payload. _Result_: if you succeed in running AcraWriter code, Themis library is installed properly and some keys are located in expected place. 
  3. Write a row with AcraStruct into database, either directly or through AcraProxy. Request this row through Acraproxy. _Result_: if in response you see decrypted payload, the scheme works properly.
- Read these docs well
- Use it!

# Acra and Themis

Acra was built using Themis cryptographic library. Themis' cryptographic services, used via Go wrapper in AcraServer and AcraProxy, and corresponding language wrappers in AcraWriters, are high-level compositions of carefully chosen, well-known cryptographic primitives. 

In the next versions, you will be able build Themis with different cryptographic backends (right now you can with OpenSSL, LibreSSL and Google's BoringSSL, but there's a number of experimental build methods for LibSodium, BearSSL and, even, CommonCrypto, available), this way either providing better security, or using implementations, which have passed industry-specific compliance audits, or fits hardware acceleration on your platform.