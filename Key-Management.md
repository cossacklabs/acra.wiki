# Keys in Acra

There are two types of keys used in Acra: 
* Transport ([Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem)) keys for protection of transport between AcraServer and AcraConnector.
* Storage keys, which AcraWriter uses for data encryption (later the data is decrypted by AcraServer).      

There can be either: 
  * One keypair for each unique `client_id`([default Zone mode](https://github.com/cossacklabs/acra/wiki/Zones)), which is used for encryption by the app and by AcraConnector (so, in fact, there can be many such keypairs, one for each `client_id`).
  * A set of Zone keys ([multiple Zone mode](https://github.com/cossacklabs/acra/wiki/Zones)).

Each Acra component has to have its own key folder (by default it is `.acrakeys`) that contains a set of keys necessary for the correct functioning of the components: 

- AcraConnector should have its own private key and server's public key to establish [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) connection with AcraServer.
- AcraServer should have: 
  - AcraConnector's public transport key and a private key for server's public key provided to AcraConnector. This is necessary for accepting connections via Secure Session from clients.
  - AcraServer's private key(s) to the public storage keys given to AcraWriter(s). This is used for decryption of AcraStructs that AcraWriter has produced.
- AcraWriter should have AcraServer's public key. This is necessary for encryption of AcraStructs in such a way that would only be read by AcraServer.

## Generating all the Acra keys in one go!

To generate the keys for AcraServer and AcraConnector:<br/>

The first step is to generate `ACRA_MASTER_KEY`, that is used to encrypt and decrypt private keys for all other Acra components. 

There are two ways of doing it:

1.1. You need to generate a 32-byte master key manually and assign it into the environment variable `ACRA_MASTER_KEY`, encoding it to `base64`, i.e.: 

```
export ACRA_MASTER_KEY="some base64 32 byte key"
```

OR

1.2. Use `acra-keymaker` to generate master key into `master.key` file and assign it into the environment variable like this:
```
$GOPATH/bin/acra-keymaker --generate_master_key=master.key
export ACRA_MASTER_KEY=`cat master.key | base64`
``` 

2. After this, the master key will be used by `acra-keymaker` for encryption of private keys before those are written to disk. Now let's generate keypairs for Acra services like this:

```
$GOPATH/bin/acra-keymaker --client_id=someid
```

Carry out these operations on the machine with AcraServer to make sure that the private keys for Acra never leak outside from the server.

The generator will generate and place 6 keys to the .acrakeys directory (you can change 
this with `--keys_output_dir` argument):

```
.acrakeys/someid
.acrakeys/someid.pub
.acrakeys/someid_server
.acrakeys/someid_server.pub
.acrakeys/someid_storage
.acrakeys/someid_storage.pub
``` 

- **AcraConnector**: <br/>
Put `.acrakeys/someid` + `.acrakeys/someid_server.pub` to AcraConnector key folder; <br/>
- **AcraServer**: <br/>
Put `.acrakeys/someid.pub` + `.acrakeys/someid_server` + `.acrakeys/someid_storage` to AcraServer key folder;<br/>
- **AcraWriter**: <br/>
Put `.acrakeys/someid_storage.pub` into any folder where your AcraWriter's function can access it.

**NOTE**: For `acra` to work properly, the key folders have to have proper permissions as set by `acra-keymaker`:
* folder 700.
* private keys 600.

## (Re)Generating only some of the keys

If you want to update or re-generate only particular keys, it can be easily done via CLI parameters to `acra-keymaker`:

- `--generate_acraserver_keys` - generates AcraServer transport keypair,
- `--generate_acraconnector_keys` - generates AcraConnector transport keypair,
- `--generate_acrawriter_keys` - generates data storage keypair to be split between AcraServer and AcraWriter.
- `--generate_acrawebconfig_keys` - generates symmetric key for AcraWebconfig's basic auth database (users database).
