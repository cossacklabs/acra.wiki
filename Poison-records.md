# Poison records

Poison records is a first of many database self-defense features planned for Acra. The goal of poison records is simple: help Acra detect situations where adversary dumps databases/tables via `SELECT *`. 

The idea is this: in normal environment, users never query all records will full-scan requests, and their selects are filtered by certain WHERE clauses. If this is your case, poison records are for you. Poison record is a flawed AcraStruct, encrypted with a special zone key. This design ensures that matching happens on cryptographic layer, but without significant computational expenses.

## How to use poison records
Installing:

```
go get github.com/cossacklabs/acra/cmd/acra_genpoisonrecord
```

Running: 

```
$GOPATH/bin/acra_genpoisonrecord
```

**NOTE**: For `acra_rollback` to work, key folder has to have proper permissions (as set originally by [acra_genkeys](Quick-start-guide#build-keygenerator-and-generate-keys)):
* folder 700
* private keys 600

In output you will get something like:
```
IiIiIiIiIiJVRUMyAAAALQ82fbECADRBA5i8JVvnrhnoazCXTtw2pce45Yo5su+HNDEOD5EgJwQmVAAAAAABAUAMAAAAEAAAACAAAABebWIj5GhhfAQ0lLAUrahrjcuI9Yjb14QFGaPBamWDVuq/EiAu8peBK17tpzuD+EDhOnyn1A5dUVAvhIlwAAAAAAAAAAABAUAMAAAAEAAAAEQAAACVs0EIAERyZhAD4FKSAaJqyMUTZ1tt97XDSxIwG+A5Njvd5q7aISgVQmhD6Fdgsnp98OkRSqSbK3ykgPwBIlFhCwm/Zcz5DRCDu+LV+1LDBPHwSgPS3o+OnOck5CXz8r0=
```
It's base64 encoded poison record that you should decode and insert into your data in db as binary data
## Some notes
`acra_genpoisonrecord` has additional parameter `--data_length` that change size of generated random data in poison record. You should use this option to adapt data inside poison records to your data. Poison records should look like another data in your db. And if you store data 1k-2k then you should use this option:
```
$GOPATH/bin/acra_genpoisonrecord --data_length=100500
```

`acra_genpoisonrecord` use a special key pair in key storage folder which uses Acraserver. This keys generated after any first query that passed through Acraserver. So if you never used Acraserver and will use `acra_genpoisonrecord`, this keys will be generated too. After that you should place this keys into Acraserver key storage folder or Acra couldn't detect poison records generated with this keys.