# Keys in Acra

There are two types of keys involved in Acra: 
* Transport (Secure Session) keys to protect transport between AcraServer and AcraProxy
* Storage keys, which AcraWriter uses to encrypt the data, later to be decrypted by AcraServer, which can either be: 
  * One main AcraServer key ([default zone mode](https://github.com/cossacklabs/acra/wiki/Zones))
  * A set of zone keys ([multiple zones mode](https://github.com/cossacklabs/acra/wiki/Zones))

Each Acra component has to have it's own key folder (`.acrakeys` by default), containing set of keys necessary for components functioning: 

- AcraProxy should have it's own private key and server's public key to establish [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) connection with AcraServer. 
- AcraServer should have: 
  - AcraProxy's public transport key and private key for server's public key given to AcraProxy.  This is used to be able to accept connections via Secure Session from clients. 
  - AcraServer private key(s) to public storage keys given to AcraWriter(s). This is used to decrypt AcraStructs AcraWriter has produced.
- AcraWriter should have public key of AcraServer. This is used to encrypt AcraStructs in a way that only AcraServer would read.

## Generating all Acra keys in one pass!

Generate keys for AcraServer and AcraProxy:

```
$GOPATH/bin/acra_genkeys --client_id=someid
```

Run this on AcraServer to make sure that private keys for Acra never were outside of it.

Generator will generate and place 4 keys to .acrakeys directory (you can change 
this with `--output` argument):

```
.acrakeys/someid
.acrakeys/someid.pub
.acrakeys/someid_server
.acrakeys/someid_server.pub
.acrakeys/someid_storage
.acrakeys/someid_storage.pub
``` 

- **AcraProxy**: Put `.acrakeys/someid` + `.acrakeys/someid_server.pub` to AcraProxy key folder; 
- **AcraServer**: Put `.acrakeys/someid.pub` + `.acrakeys/someid_server` + `.acrakeys/someid_storage` to AcraServer key folder;
- **AcraWriter**: Put `.acrakeys/someid_storage.pub` to any folder where you AcraWriter's function can access it

**NOTE**: For `acra` to work properly, key folders has to have proper permissions as set by `acra_genkeys`:
* folder 700
* private keys 600

## Generating / rotating only some of the keys

... is done via CLI parameters to `acra_genkeys`: 

* `acraserver` - generate AcraServer transport keypair
* `acraproxy` - generate AcraProxy transport keypair
* `storage` - generate data storage keypair to be split between AcraServer and AcraWriter.