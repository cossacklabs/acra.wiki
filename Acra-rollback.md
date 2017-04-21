# Rollback 

Encrypting your sensitive data feels like an extremely one-way process - but what do you do if you change your mind, need to change the key layout (i.e. go from zoneless to zones or vice-versa), or re-generate all keys?

The answer is rollback. You could easily do the rollback yourself  - by crafting special requests within your app, accumulating result and then converting it into database inserts again. However, we've created a simple utility to help you generate clean SQL dump out of a protected one. 

For the sake of security, it is desirable to perform such procedures **only** on AcraServer. 

## Building the rollback utility

Installing:

```
go get github.com/cossacklabs/acra/cmd/acra_rollback
```

Running: 

```
$GOPATH/bin/acra_rollback
```

**NOTE**: For `acra_rollback` to work, the key folder has to have proper permissions (as originally set by [acra_genkeys](Quick-start-guide#build-keygenerator-and-generate-keys)):
* folder 700,
* private keys 600.

## How it works

To decrypt the protected data, the utility will make a request to your database using query from parameter `--select`, which must return:
- a single column that stores the encrypted data in simple mode (a mode without zones).
- two columns with `--zonemode` parameters if zones are used. The first column should be zone_id, the second - encrypted data payload. 

After decrypting the data, the utility can:

* Simply generate the SQL dump with `insert` queries for you to evaluate and execute later at your own considerations.
* Execute the queries from `insert` CLI parameter with replacing placeholder `$1` on the decrypted data.

By default, the data will be put into [hex](https://www.postgresql.org/docs/9.0/static/datatype-binary.html#AEN5110) format like `E'\\xDECRYPTED DATA'`. You can change the format to escape with `--escape` flag.

**Note:** right now, rollback supports only [WholeCell](Storage-Models) mode. [InjectedCell](Storage-Models) support coming at some point, when we have a spare minute.

Here's `acra_rollback` CLI syntax:

```
--client_id string
    Client id should be the name of file with private key.
--connection_string string
    The connection string for db (sslmode=disable parameter will be automatically added).
--escape
    Escape bytea format.
--execute
    Execute inserts.
--insert string
    Query for insertion of decrypted data with placeholders (pg: $1).
--keys_dir string
    Folder from which the keys will be loaded (default ".acrakeys").
--output_file string
    File for storing inserts' queries (default "decrypted.sql").
--select string
    Query for fetching data for decryption.
--zonemode
    Turn on zone mode
```

* `--client_id` id of client, that was used for encryption. Example: `--client_id=someid`.
* `--connection_string` connection string to postgresql in format `dbname=<DBNAME> host=<HOST> port=<PORT> user=<USER> password=<PASSWORD>`.
* `--escape` change decrypted data output format from `hex` to `escape`.
* `--execute` with this flag all `insert` queries will be executed.
* `--insert` insert sql query for executing or writing to the file with replacing placeholder (`$1`) on decrypted data. Example: `insert into decrypted_data_table (data) values ($1);`.
* `--keys_dir` path to the folder where the utility will search for private keys for decryption (using <client_id> or <zone_id>).
* `--output_file` filename or path to file which will be used for dump insert queries.
* `--select` query that will be used for fetching data for decryption. The query should return two columns (zone id, encrypted data) with `--zonemode` flag and one column with encrypted data without this parameter (default).  

Quote escaping for command line would turn a typical request into either:

__(single-quote syntax with $ escaping)__

```
./acra_rollback --client_id=client --connection_string="dbname=acra user=postgres password=postgres host=127.0.0.1 port=5432" --output_file=out.txt --select="select data from test_example_without_zone;" --insert="insert into test_example_without_zone values(\$1);"
```

__(double-quote syntax)__

```
./acra_rollback --client_id=client --connection_string="dbname=acra user=postgres password=postgres host=127.0.0.1 port=5432" --output_file=out.txt --select="select data from test_example_without_zone;" --insert='insert into test_example_without_zone values($1);'
```

## Sample queries

Example without `--zonemode`: `select encrypted_data from some_table;`

Example with `--zonemode`: `select zone_id, encrypted_data from some_table;`
* `--zonemode` tells the utility to fetch two columns and to use the first for decrypting with zone.

## Poison records

As for now, `acra_rollback` ignores poison records. Security-wise, the consideration is that if you can run CLI commands on the server that holds all the private keys, you can compromise the system anyway. 