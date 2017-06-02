# Using Acra to Protect Your Django App
This tutorial is an extensive step-by-step guide for those who have never used Themis and Acra before. If you have had some experience in using Themis/Acra, you can find a [much shorter version](https://github.com/cossacklabs/acra/wiki/Tutorial-djangoproject) in our GitHub Wiki. If it’s your very first encounter with Acra, keep reading.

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
