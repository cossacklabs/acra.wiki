# Zones

Zones are the way to cryptographically compartmentalise records in an already-encrypted environment. Zones rely on different private keys on the server side. 

The idea is very simple (yet quite specific to some use-cases): when we store sensitive data, it's frequently related to users / companies / some other binding entities. These entities could be described through some real-world identifiers, or (preferably) random identifiers, which have no computable relationship with the protected data.

Acra uses this identifier to also identify, which key to use for decryption of a corresponding AcraStruct. 

## How zones work

When analysing the database output stream, Acra Server searches for certain strings called Zone IDs. They let Acra know that within this record a private key corresponding to the Zone ID should be used for the actual decryption of AcraStructs. It will only work if the user explicitly formats the output for Zone ID to precede the AcraStruct.

## Default zone

If you extend this Zone concept to all Acra's behaviours, you'll see that zoneless mode is just using one default zone, which doesn't require zone_id. In future, both documentation and behaviour will be aligned with this idea.

## Running AcraServer in zone mode

For AcraServer to be actually able to decrypt something, your AcraStructs-generating code must be written with [Zones in mind](https://github.com/cossacklabs/acra/wiki/AcraProxy-and-AcraWriter#client-side-with-zones).

```
$GOPATH/bin/acraserver --db_host=127.0.0.1 --zonemode
```

## More information

* [Data flow](Architecture-and-data-flow#data-flow-with-zones-reading-data): Simplified data flow for Zone-based encryption/decryption processes.
* [Tuning Acra](Tuning-Acra): Zones affect certain tuning strategies for increased performance / security. 
* [Using zones on client](AcraProxy-and-AcraWriter#client-side-with-zones): Practical HowTo
