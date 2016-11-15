![](wiki/Images/generalarch.png)

**Acra components**

- _AcraServer_ - separate daemon, ran in isolated environment (separate container / virtual machine), responsible for holding all the secrets required to decrypt the data, and actually decrypting this data. 
- _AcraWriter_ - client-side library, which integrates into app flow either through ORM or directly, and provides means to generate AcraStructs (**ADD LINK**)
- _AcraProxy_ - client-side daemon, running in a separate user / separate container, which pretends to be legitimate database listener, redirecting all queries to AcraServer and, upon receiving results, feeding it back to the app. 

## Data flow: reading data

Reading data does not require a lot of modifications, just point the database address to AcraProxy and you're good to go:

1. Application sends database request to AcraProxy, which pretends to be database listener. 
2. AcraProxy sends that request to AcraServer via Secure Session (socket protection protocol). 
3. AcraServer sends a request to the database, receives an answer. 
4. If AcraServer, while parsing the answer, notices the presence of AcraStruct, AcraServer attempts to decrypt it and replace AcraStruct with plaintext result in the answer, adjusting answer's size. If decryption fails, AcraServer just forwards an answer as is.
5. AcraServer returns data to AcraProxy, which returns them to an application, as if they'd come from the database itself.

## Data flow: writing data

Writing data requires slightly more modifications:

- Adding AcraWriter as dependency for your app (involves building and installing [themis](https://www.github.com/cossacklabs/themis) cryptographic library).