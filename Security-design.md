## Security design

Acra is built to provide selective encryption only to records which require such protection. To achieve that, AcraWriter provides app developer with means to encrypt these records via wrapping anything in a function, which outputs [AcraStructs](https://github.com/cossacklabs/acra/wiki/AcraStruct), crypto container decryptable by AcraServer, and then store it in a database. 

As any secret that is being held within an app (passwords in config files) can be leaked, and there are reasons why developer might not want to use user password as a secret (not all systems have to be end-to-end, even though we'd like it to be that way), good trust model is using asymmetric cryptography to "send" this data to some remote party, for which we only have public key. Leakage of this public key is insufficient to decrypt anything from database. 

### Threat model

We expect that anything, apart from AcraServer, can be compromised and any piece of data can be leaked outside the system. 

Our goal is to provide two guarantees: 

**G1**: If the attacker compromises the system in a way, in which he collects all the data from any (or all) components other than AcraServer and AcraServer remains uncompromised, he does not get sufficient data to decrypt protected entries. 

More specifically, AcraServer's key storage is 'crown of jewels' of the whole security scheme and should be protected with typical server security measures.

**G2**: If the attacker alters app behavior in a way, which makes an app legitimately request all the protected data from a database, become suspicious of app's abnormalities, detect possible 'configuration picking' attempts and set alarms / panic blocks.

... and additional third one, in case of using Zone keys: 

**G3**: If the attacker compromises the system in a way, in which he modifies the app's behavior to extract all protected records, and these records are protected using Zone keys, he will need to reverse-engineer storage model and Zone identification to be able to correctly request all of them. This guarantee should be achieved cryptographically, not programmatically.

### G1: Cryptographic model

To provide G1, we've composed a special cryptosystem, based on well-known high-level primitives and simple design. 

Before generating each AcraStruct, AcraWriter generates a keypair of throwaway keys, which are used in encryption process and then get zeroed in memory once the process is finished.

AcraStruct contains three meaningful bits of data:
- [Secure Cell](https://github.com/cossacklabs/themis/wiki/Secure-Cell-cryptosystem)-encrypted input with random key RK,
- [Secure Message](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem)-encrypted RK, with  with AcraServer's Public Key (or Zone key, see Zones in [Client Side](https://github.com/cossacklabs/acra/wiki/AcraProxy-and-AcraWriter) doc) and one-time random Throwaway Private Key.
- Throwaway Public Key

AcraServer, upon receiving and detecting valid AcraStruct, is able to: 
- Extract Throwaway Public Key (TPK)
- Decrypt asymmetric envelope with TPK and Acra's Private Key (or [Zone key](https://github.com/cossacklabs/acra/wiki/AcraProxy-and-AcraWriter)). 
- Out of decrypted envelope extract Random Key RK for Secure Cell container.
- Decrypt Secure Cell, extract payload
- Reconstruct database answer in a way, in which AcraStruct is replaced by decrypted data. 

This, essentially, makes AcraServer the only place to have sufficient secrets to decrypt AcraStruct. 

### G2: Detection and mitigation

Due to deep integration of Acra into application data flow, Acra can detect suspicious activity in growing list of places:
- Connections to AcraProxy
- AcraServer listener
- Requests to AcraServer
- Database responses via Acra Server
- Data content coming from AcraWriter-Database-AcraServer roundtrip

Right now, we've implemented first few sample triggers to outline the metholodogy: 
- Attempts to extract whole tables with sensitive data by poisoning them with records, that never get selected other than via SELECT *.
- Inaccurate connection attempts to AcraProxy from processes not matching expected condition (if users running AcraProxy / App itself are on the same VM / machine). Conditions can be process names, name substrings, etc. 

Many more are planned in future releases. 

Once the trigger is triggered, an automatic reaction can be executed:
- notify 3rd party monitoring / alarm system.
- stop data decryption.

### G3: Add encryption context

By differentiating sensitive data via [zones](https://github.com/cossacklabs/acra/wiki/Architecture-and-data-flow#data-flow-with-zones-writing-data), Acra users can build additional layer of security: 
- Zone keys are used to encrypt AcraStruct's RK section, so that only by knowing correct zone AcraServer is able to pick the right key and decrypt the data: limits the leak scope for every private key even if AcraServer is partially compromised.
- Zone IDs are used as context when encrypting Secure Cell, providing additional protection.

 Zone data are supplied to an app via json like {"id": "...", "public_key": "..."} from [[http api | AcraProxy-and-AcraWriter]] or [[console utility | AcraProxy-and-AcraWriter ]].  