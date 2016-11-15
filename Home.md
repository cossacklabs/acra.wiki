# What is Acra?

Acra is a transparent encryption daemon, built with certain special features:
- several layers of access compartmentation to secrets to enforce better security and detect malicious behavior early.
- special architecture, which enforces high level of usability for developers and security for the data their apps accumulate.

Acra provides you with two essential components: 
- one (_AcraServer_) sits between your application and database, listens silently to all traffic coming from database, and, in correct conditions, decrypts payload.
- the other (_AcraWriter_) just writes data in a fashion, which is decryptable only by AcraServer.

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




