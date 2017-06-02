# Using Acra to Protect Your Django App
> This tutorial is an extensive step-by-step guide for those who have never used Themis and Acra before. If you have had some experience in using Themis/Acra, you can find a [much shorter version](https://github.com/cossacklabs/acra/wiki/Tutorial-djangoproject) in our GitHub Wiki. If it’s your very first encounter with Acra, keep reading.

## Intro
Acra is database security suite, which protects you against data leaks and many typical application threats through strong selective encryption and intrusion detection capabilities. 
It is built on our [Themis](https://www.cossacklabs.com/themis/) cryptographic library with extreme security and usability for developers in mind.

Acra is most useful for:

- Selective protection of sensitive data, 
- Autosharded databases,
- Microservices,
- Situations with severe time constraints (aka burning deadlines).

Acra is developer-oriented, with convenient infrastructure, and it easily provides strong security and full granular control of your data. 

Acra consists of:

- AcraServer - a separate daemon that runs in an isolated environment (separate virtual machine or physical server), which is responsible for holding all the secrets required to decrypt the data and for actually decrypting this data.
- AcraWriter - a client-side library, which integrates into the app flow either through ORM or directly, and provides the means to encrypt the sensitive data via generating AcraStructs.
- AcraProxy - a client-side daemon that runs under a separate user / in a separate container, and which acts as a database listener that redirects all the queries to AcraServer and feeds the results back to the app.
 
[[https://raw.githubusercontent.com/wiki/cossacklabs/acra/Images/acra_simple_scheme.png]]

This tutorial guides you through a typical process of integrating Acra into a Python web app. More specifically - into an app running on Django framework using a popular example many Django users start their development journey with - [djangoproject.com](https://github.com/django/djangoproject.com) repository. We’ll integrate Acra into it to provide cryptographic protection of blog posts.

## Security model
Acra provides selective encryption and only protects the records you want to protect. 
With AcraWriter, the records to be encrypted are wrapped in a function that outputs an AcraStruct (cryptographic container decryptable by AcraServer). AcraStruct is then stored in a database.

In Acra’s threat model, we assume that anything but AcraServer can be compromised and that any piece of data can leak outside. For Acra to stay secure, only AcraServer must stay secure. However, if AcraServer is compromised, the whole implementation of Acra will make no sense. 

With Acra we strive to provide 2 main programmatic security guarantees: 

- G1: Even if all the other parts of the system are compromised, as long as AcraServer is secure, the attacker won’t collect enough data for decryption of the protected materials (database entries in our case). 


- G2: If the attacker alters the app’s behaviour in such a way that makes it request all the protected (encrypted) data from the database, AcraServer detects it and reacts accordingly by triggering pre-set alarms and panic blocks. This is currently carried out with the help of poison records in the database, which would never have been called up - except for an event of a hack/breach. In the future, more intrusion detection features besides poison records are planned.