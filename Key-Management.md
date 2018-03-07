# Keys in Acra

There are two types of keys used in Acra: 
* Transport ([Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem)) keys for protection of transport between AcraServer and AcraProxy.
* Storage keys, which AcraWriter uses for data encryption (later the data is decrypted by AcraServer).      

There can be either: 
  * One main AcraServer key ([default Zone mode](https://github.com/cossacklabs/acra/wiki/Zones)).
  * A set of Zone keys ([multiple Zone mode](https://github.com/cossacklabs/acra/wiki/Zones)).

Each Acra component has to have its own key folder (by default it is `.acrakeys`) that contains a set of keys necessary for the correct functioning of the components: 

- AcraProxy should have its own private key and server's public key to establish [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) connection with AcraServer. 
- AcraServer should have: 
  - AcraProxy's public transport key and a private key for server's public key provided to AcraProxy. This is necessary for accepting connections via Secure Session from clients. 
  - AcraServer's private key(s) to the public storage keys given to AcraWriter(s). This is used for decryption of AcraStructs that AcraWriter has produced.
- AcraWriter should have AcraServer's public key. This is necessary for encryption of AcraStructs in such a way that would only be read by AcraServer.

## Generating all the Acra keys in one go!

To generate the keys for AcraServer and AcraProxy:

```
$GOPATH/bin/acra_genkeys --client_id=someid
```

Carry out this operation on the machine with AcraServer to make sure that the private keys for Acra never leak outside from the server.

The generator will generate and place 6 keys to the .acrakeys directory (you can change 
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
- **AcraWriter**: Put `.acrakeys/someid_storage.pub` into any folder where your AcraWriter's function can access it.

**NOTE**: For `acra` to work properly, the key folders have to have proper permissions as set by `acra_genkeys`:
* folder 700.
* private keys 600.

## (Re)Generating only some of the keys

(Re)Generating only some of the keys is done via CLI parameters to `acra_genkeys`: 

* `acraserver` - generate AcraServer transport keypair,
* `acraproxy` - generate AcraProxy transport keypair,
* `storage` - generate data storage keypair to be split between AcraServer and AcraWriter.