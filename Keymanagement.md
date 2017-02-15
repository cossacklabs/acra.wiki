# Keys in Acra

There are three types of keys involved in Acra: 
* Secure Session keys to protect transport between AcraServer and AcraProxy
* Keys, which AcraWriter uses to encrypt the data, later to be decrypted by AcraServer, which can either be: 
  * One main AcraServer key ([default zone mode](https://github.com/cossacklabs/acra/wiki/Zones))
  * A set of zone keys ([multiple zones mode](https://github.com/cossacklabs/acra/wiki/Zones))

## Generating all Acra keys in one command!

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

