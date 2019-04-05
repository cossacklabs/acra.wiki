| :warning: Attention! This documentation is for Acra v0.82.0. Please visit [Cossack Labs Documentation Server: AcraRollback](https://docs.cossacklabs.com/pages/acrarollback/) for the latest version of this documentation page.  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# Rolling back your database 

Encrypting your sensitive data might feel like a solely one-way process — but what to do if you change your mind, need to change the key layout (i.e. go from zoneless mode to using Zones or vice-versa), or re-generate all the keys? Perform a rollback!
You could do the rollback yourself — by crafting special requests within your app, accumulating the result and then converting it into database inserts again. However, we've created a convenient utility to help you generate a clean SQL dump from an existing protected one. 

> WARNING: For security reasons, we advise you to perform the following procedures on AcraServer **exclusively**. 

## Building the Acra rollback utility

Installing:

```bash
go get github.com/cossacklabs/acra/cmd/acra-rollback
```

> Note: since [0.77.0](https://github.com/cossacklabs/acra/releases/tag/0.77.0) `acra-rollback` requires Go version >= 1.8.

Running (see the full example query below): 

```bash
$GOPATH/bin/acra-rollback --postgresql_enable
# or for MySQL database:
$GOPATH/bin/acra-rollback --mysql_enable
```

**NOTE**: For `acra-rollback` to work, the key folder has to have the proper permissions (as originally set by [acra-genkeys](Quick-start-guide#build-keygenerator-and-generate-keys)):
* folder 700,
* private keys 600.

## How it works

To decrypt the protected data, the utility will make a request to your database using query from parameter `--select`, which must return:
- a single column that stores the encrypted data in simple mode (a mode without Zones).
- two columns with `--zonemode_enable` parameters if Zones are used. The first column should be zone_id, the second - encrypted data payload. 

After decrypting the data, the utility can:

* Simply generate the SQL dump with `insert` queries for you to evaluate and execute later, at your own risk.
* Execute the queries from `insert` CLI parameter with replacing placeholder `$1` on the decrypted data.

By default, the data will be put into the [hex](https://www.postgresql.org/docs/9.0/static/datatype-binary.html#AEN5110) format (i.e. `E'\\xDECRYPTED DATA'`). You can change the format to escape with `--escape` flag.

**Note:** Currently, the Acra rollback only supports [WholeCell](Storage-Models) mode. [InjectedCell](Storage-Models) support is coming at some point.

Here's `acra-rollback` CLI syntax:

```
--client_id
    Client id should be name of file with private key
--config_file
    path to config
--connection_string
    Connection string for db
--dump_config
    dump config
--escape
    Escape bytea format
--execute
    Execute inserts
--insert
    Query for insert decrypted data with placeholders (pg: $n, mysql: ?)
--keys_dir
    Folder from which the keys will be loaded (default ".acrakeys")
--mysql_enable
    Handle MySQL connections
--output_file
    File for store inserts queries (default "decrypted.sql")
--postgresql_enable
    Handle Postgresql connections
--select
    Query to fetch data for decryption
--zonemode_enable
    Turn on zone mode
```

* `--client_id` — ID of client, which was used for encryption. Example: `--client_id=someid`.
* `--config-file` — path to configuration file (use config file instead CLI arguments, see example in [configs/acra-rollback.yaml](https://github.com/cossacklabs/acra/blob/master/configs/acra-rollback.yaml)).
* `--connection_string` — connection string to postgresql in format `dbname=<DBNAME> host=<HOST> port=<PORT> user=<USER> password=<PASSWORD>`.
* `--escape` — change decrypted data output format from `hex` to `escape`.
* `--execute` — with this flag all the `insert` queries will be executed.
* `--insert` — insert SQL query for executing or writing to the file, replacing placeholder (`$1`) on the decrypted data. Example: `insert into decrypted_data_table (data) values ($1);`. 
* `--keys_dir` — path to the folder where the utility will search for private keys for decryption (using `<client_id>` or `<zone_id>`).
* `--mysql_enable` — use this flag to work with MySQL database.
* `--output_file` — filename or path to the file which will be used for dump insert queries.
* `--postgresql_enable` — use this flag to work with PostgreSQL database.
* `--select` — query that will be used for fetching data for decryption. The query should return two columns (Zone ID, encrypted data) with `--zonemode_enable` flag and one column with encrypted data without this parameter (default).  
* `--zonemode_enable` tells the utility to fetch two columns and to use the first for decrypting with a Zone.

Quote escaping for command line would turn a typical request into either:

**double-quote syntax with $ escaping**

```
$GOPATH/bin/acra-rollback --client_id=client --postgresql_enable --connection_string="dbname=acra user=postgres password=postgres host=127.0.0.1 port=5432" --output_file=out.txt --select="select data from test_example_without_zone;" --insert="insert into test_example_without_zone values(\$1);"
```

**single-quote syntax**

```
$GOPATH/bin/acra-rollback --client_id=client --postgresql_enable --connection_string="dbname=acra user=postgres password=postgres host=127.0.0.1 port=5432" --output_file=out.txt --select="select data from test_example_without_zone;" --insert='insert into test_example_without_zone values($1);'
```

## Sample queries

- Example without `--zonemode_enable`:<br/>
`select encrypted_data from some_table;`

- Example with `--zonemode_enable`:<br/>
`select zone_id, encrypted_data from some_table;`

## Decrypting AcraStructs encrypted without zones

You need pass the following as arguments:
* `--postgresql_enable` or `--mysql_enable` to select database type;    
* select SQL query for fetching data from database `-select "select data from data_table;"`;    
* insert SQL query with placeholder `$1` in which place will be inserted data or 
binded for inserting directly to database (if you will use `--execute` param) `--insert 'insert into test_insert(data) values($1);`
* client id for finding key `--client_id=onekey`;    
* connection string that will be used to connect to db `--connection_string="dbname=some_database user=postgres password=postgres host=127.0.0.1 port=5432"`.    

The script will search for the key in thr `.acrakeys` folder with name `<client_id>`, then generate SQL insert queries to file `decrypted.sql`. If you use `--execute` argument, the script will insert data into the database, too. If you don't want to create the output file while executing an insert, pass the empty filename as `--output_file=""`

```
$GOPATH/bin/acra-rollback --postgresql_enable --select "select data from data_table;" --insert 'insert into test_insert(data) values($1);' --connection_string="dbname=some_database user=postgres password=postgres host=127.0.0.1 port=5432" --client_id=onekey
```

## Decrypting AcraStructs encrypted with zones

Same as above, but:

* use `--zonemode_enable` parameter;
* you don't need pass the client id;
* the provided SELECT SQL query must fetch zone and data from the database and zone should be first `--select "select zone, data from data_table;"`
* all zone private keys should be placed in teh keys directory (`.acrakeys` by default).

```
$GOPATH/bin/acra-rollback --postgresql_enable --select "select zone, data from data_table;" --insert 'insert into test_insert(data) values($1);' --connection_string="dbname=some_database user=postgres password=postgres host=127.0.0.1 port=5432" --zonemode_enable
```

## Saving decrypted data to the file 

Instead of inserting the data back into the database, you can print it to the output file and handle it later. Change the `insert` query to simple `'$1;'` like this:

```
$GOPATH/bin/acra-rollback --client_id=client --postgresql_enable --connection_string="dbname=acra user=postgres password=postgres host=127.0.0.1 port=5432" --output_file=data.txt --select="select data from test_example_without_zone;" --insert='$1;'
```

If the decryption is successful, `data.txt` will contain the encrypted data separated by `\n`.


## Poison records

`acra-rollback` currently ignores poison records. Security-wise, the consideration is that if you can run CLI commands on the server that holds all the private keys, you can compromise the system anyway. 
     
| :warning: Another reminder! This documentation is for Acra v0.82.0. For the latest documentation, example projects, tutorials, demos, and additional materials please visit [Cossack Labs Documentation Server](https://docs.cossacklabs.com/products/acra/).  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|