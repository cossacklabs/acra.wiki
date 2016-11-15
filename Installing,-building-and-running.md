## Step 1. install themis

```
git clone https://github.com/cossacklabs/themis.git
cd themis
make
sudo make install
```

## Step 2. build acraserver 

```
git clone https://ph.cossacklabs.com/diffusion/ACRA/acra.git
cd acra
go build acra/main
```

## Step 3. build acraproxy??? 

**CHECK THIS BEFORE RELEASE**

## Step 4. Generate Acraserver key for AcraProxy

Let's say our AcraProxy id is `test_id`:

```
go build acra_gen_keys
./acra_gen_keys -key_name=test_id_server
```

`acra_gen_keys` will generate keypair into ~/.ssession (or any other, given as parameter -output=/path/to/dir). You will later need `test_id_server.pub` from this keypair for AcraProxy.

Similarly, keys for AcraProxy are generated (and test_id.pub should go to ~/.ssession of AcraServer)

# Launching AcraServer

> Warning. Syntax is subject to change in nearest version: right now it replicates first production prototype. If you bind anything to this syntax, mind of possible changes in nearest future.

```
./main -db_host=127.0.0.1
```

### Quick launch with zones enabled

```
./main -db_host=127.0.0.1 -z
```

### Poison records handling

Shut down if poison record is enabled:

```
./main -db_host=127.0.0.1 -s
```

Run a script if poison record is matched in input stream:

```
./main -db_host=127.0.0.1 -script=/path/to/file
```

Shut down and run a script: 

```
./main -db_host=127.0.0.1 -script=/path/to/file -s
```

### Logging

```
./main -db_host=127.0.0.1 -v
```

### Explicit server_id

```
./main -db_host=127.0.0.1 -server_id=some_name
```

Used as identifier for Secure Session between AcraProxy and AcraServer, can be used to check correctness of AcraProxy setup. **CHECK THIS BEFORE RELEASE**

### Listen on custom port

```
./main -db_host=127.0.0.1 -port=3000
```

**CHECK THIS BEFORE RELEASE** : WHAT IS DEFAULT ONE?

### Switch PostgreSQL driver to `escape_bytea` (`hex` mode by default)

```
./main -db_host=127.0.0.1 -escape_bytea
```

Before PostgreSQL 9 only escape_bytea mode was present. Now `hex` mode is default during install.

