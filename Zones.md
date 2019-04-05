| :warning: Attention! This documentation is for Acra v0.82.0. For the latest documentation, examples, tutorials, and demos, please visit [Cossack Labs Documentation Server: Zones in Acra](https://docs.cossacklabs.com/pages/documentation-acra/#zones) for the latest version of this documentation page.  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# Zones

Zones are the way to cryptographically compartmentalise records in an already-encrypted environment. Zones rely on different private keys on the server side. 

The idea behind Zones is very simple (yet quite specific to some use-cases): when we store sensitive data, it's frequently related to users / companies / some other binding entities. These entities could be described through some real-world identifiers, or (preferably) random identifiers, which have no computable relationship to the protected data.

Acra uses this identifier to also identify, which key to use for decryption of a corresponding AcraStruct. 

## How Zones work

When analysing the database output stream, AcraServer searches for certain strings called Zone IDs. They let Acra know that within this record a private key corresponding to the Zone ID should be used for the actual decryption of AcraStructs. It will only work if the user explicitly formats the output for Zone ID to precede the AcraStruct.

## Default zone

If you extend the Zone concept to all Acra's behaviours, you'll see that a zoneless mode is actually using one default zone, which doesn't require a Zone ID (zone_id).

## Running AcraServer in Zone mode

For AcraServer to be actually able to decrypt something, your AcraStructs-generating code must be written with [Zones in mind](https://github.com/cossacklabs/acra/wiki/AcraConnector-and-AcraWriter#client-side-with-zones).

```
$GOPATH/bin/acra-server --db_host=127.0.0.1 --zonemode_enable
```

## More information

* [Data flow](Architecture-and-data-flow#data-flow-with-zones-reading-data): Simplified data flow for Zone-based encryption/decryption processes.
* [Tuning Acra](Tuning-Acra): How Zones affect certain tuning strategies for increased performance / security. 
* [Using Zones on client](AcraConnector-and-AcraWriter#client-side-with-zones): A practical How-To.

| :warning: Another reminder! This documentation is for Acra v0.82.0. For the latest documentation, example projects, tutorials, demos, and additional materials please visit [Cossack Labs Documentation Server](https://docs.cossacklabs.com/products/acra/).  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|