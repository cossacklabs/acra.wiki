# What is Acra?

Acra is a transparent encryption daemon, built with certain special features:
- several layers of access compartmentation to secrets to enforce better security and detect malicious behavior early.
- special architecture, which enforces high level of usability for developers and security for the data their apps accumulate.

Acra provides you with two distinct security roles components: 
- one (_AcraServer_) sits between your application and database, listens silently to all traffic coming from database, and, in correct conditions, decrypts payload.
- the other (_AcraWriter_) just writes data in a fashion, which is decryptable only by AcraServer.
- there also is a helper role (_AcraProxy_), which helps integrate AcraServer connection into the app in the most user-friendly fashion.

One of the key design goals was to ensure that engineering behind security guarantees is compatible with modern software development practices: 
- with typical division between application and database
- with arbitrary number of application hosts, consumer microservices and database nodes
- high level of abstraction in database consumption patterns in app code. 

Security design goals are rather simple (guarantees are explored further in Security design): 
- No amount of leaked data and secrets outside AcraServer would be sufficient to decrypt data stolen from the database. This should be achieved by cryptography rather than general system design. 
- Any alternation of app's data consumption in un-authorized manner should be noticed, reported and prevented: 
   - Acra provides a number of alarm triggers, which user is able to configure to build unique combination of criterias to detect potentially suspicious behavior.
   - Acra provides a number of panic scripts, which either shut down decryption, shut down db connection, or provide other threat isolation methods.
   - These features are controlled programmatically and are built for modern automated environments.

## Getting started with Acra

Installing Acra is fairly simple. While in future most of these actions might be covered by package installer, early adopters will need to explore this by hand, like our fathers did when conquered new continents. 

- Have an application, written in either Ruby, Python, PHP, Node.js or GoLang, that runs on Linux from some user. 
- [Download and build Acra](https://github.com/cossacklabs/acra/wiki/Install-build-run)
- Generate keypair, which will identify this AcraProxy, using `acra_genkeys` utility, specifying some <client_id> AcraServer will know this AcraProxy instance by.
- Deploy AcraProxy:
  - Add another user on that machine, especially for AcraProxy.
  - Deploy AcraProxy binaries there.
  - Place generated keys by `acra_genkeys` `client_id` and `cliend_id_server.pub` to .acrakeys folder
  - Run AcraProxy as a service from this user. 
- Deploy AcraServer: 
  - Place generated keys by `acra_genkeys` `client_id.pub` and `client_id_server` to .acrakeys folder
  - Copy AcraServer public key / Zone key to `.acrakeys` folder of: 
    - AcraProxy's user folder
    - Any user that runs AcraWriter code
- Read these docs well
- Use it!

## Acra availability and roadmap

Current version of Acra was developed in close cooperation with one of our early adopters, and suited specifically for their technological stack - Python, GoLang and PostgreSQL. Right now it builds fairly consistently across most Debian Linux-based distros. We've ported AcraWriter libs to PHP, Node.js and Ruby during 'productisation' phase as well.

Upon stabilizing core feature-set and infrastructure, we intend to expand: 
- languages (maybe even via providing AcraStruct straight from Themis)
- databases (mongodb, elastic and mysql planned)
- OSes (at least more flavours of linux are planned)