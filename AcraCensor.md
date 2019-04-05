| :warning: Attention! This documentation is for Acra v0.82.0. Please visit [Cossack Labs Documentation Server: AcraCensor — Acra's firewall](https://docs.cossacklabs.com/pages/documentation-acra/#acracensor-acra-s-firewall) for the latest version of this documentation page.  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# AcraCensor

## AcraCensor — Acra’s firewall

AcraCensor is a separate SQL firewall module for AcraServer that checks every incoming request. AcraCensor will let the allowed queries through to the database and return an error on forbidden ones. AcraCensor can be configured for your exact use case, allowing to setup a whitelist and a blacklist for tables, query patterns, and exact queries. AcraCensor works with both MySQL and PostgreSQL protocols. It is built on top of [this sqlparser](https://github.com/xwb1989/sqlparser), which works a bit better with MySQL protocol.

AcraServer starts AcraCensor if a configuration rules' file is present. You should set up the path for AcraCensor's configuration file using `--acracensor_config_file` parameter in [`acra-server.yaml` configuration](https://github.com/cossacklabs/acra/blob/master/configs/acra-server.yaml). The [acra/configs](https://github.com/cossacklabs/acra/tree/master/configs) folder stores an example of the configuration settings for a firewall created based example from [`configs/acra-censor.example.yaml`](https://github.com/cossacklabs/acra/blob/master/configs/acra-censor.example.yaml). You can use this example config as a template for your own, using the database of your choice.


Starting AcraCensor using exact configuration file:

```
$GOPATH/bin/acra-server --acracensor_config_file=configs/acra-censor.example.yaml --client_id=client_name --incoming_connection_host=acra.connector.host --db_host=postgresql.db.host 
```

Refer to [AcraServer](https://github.com/cossacklabs/acra/wiki/How-AcraServer-works) documentation page to see the other AcraServer's configuration options.


## Configuring AcraCensor rules

This is an example configuration file for AcraCensor. The file describes several handlers. Their position in the file represents their priority of processing. 

We suggest the next structure of handlers for better security: put `query_capture` first to log every query into the `censor_log`, then put `query_ignore` to ignore some database-specific control queries that occur when the database is starting and when the database drives check connections, then put the `blacklist` handler to block all the unwanted queries, and finally put the `whitelist` handler to allow some specific "normal" queries.

```
ignore_parse_error: false
handlers:
  - handler: query_capture
    filepath: censor_log
    
  - handler: query_ignore
    queries:
      # mysql queries AcraCensor will ignore
      - ROLLBACK
      - SET AUTOCOMMIT = 0
      - SHOW VARIABLES LIKE 'sql_mode'
      - show collation where `Charset` = 'utf8' and `Collation` = 'utf8_bin'

  - handler: blacklist
    queries:
      - select data_raw from plaintext_table
    tables:
      - acrarollback_output
    patterns:
      - "SELECT password from users %%WHERE%%"
      - "SELECT * from users where type=private"

  - handler: whitelist
    queries:
    tables:
      - pets
    patterns:
      - "SELECT * from users where type=public"
```

See the explanation for each handler below, in order of importance.

## Ignoring specific queries

It might be useful not to apply whitelist/blacklist rules to some exact queries, for example, the SQL queries on starting up the database. 

We suggest looking into [tests/acra-censor_configs](https://github.com/cossacklabs/acra/tree/master/tests/acra-censor_configs) to see which PostgreSQL and MySQL queries we've added to ignore list for running integration tests.

AcraCensor compares each input query with queries from the `query_ignore` list. If there is a match, the query is being allowed through and no blacklist/whitelist rules are applied. 


## Whitelist and blacklist

There are two basic settings types for AcraCensor: 

- The **whitelist**, which allows something specific and restricts/forbids everything else. 
- The **blacklist**, which allows everything and forbids something specific.  

For each list, there are settings that regulate:

- Queries,
- Tables,
- Patterns.

You can setup the whitelist and the blacklist separately or simultaneously. 
The order of priority for the lists is defined by their order in the configuration file.
Priority of work for one of the lists is the following: `queries`, followed by `tables`, followed by `rules`. 

### Queries     

Queries work in the following manner: the queries addressed to the database are alternately checked (lines are compared) for the queries matching the ones that the firewall needs to block/allow. If there is a match, the query addressing the database is blocked and a corresponding error is returned (if it’s AcraCensor’s blacklist at work) or the query is allowed through (if it matches a record in the whitelist of AcraCensor).     
    
There are no restrictions for the query types (`SELECT`, `INSERT`, `UNION`, etc.).

### Tables

Tables work in the following manner: names of tables are alternately extracted from the queries that address the database and each table is compared with the list of tables from the configuration file. If a matching table is detected, the query is blocked and the corresponding error is returned (if it is AcraCensor’s blacklist at work) or allowed (if it matches a record in the whitelist of AcraCensor).    

There is a restriction for query types: only `SELECT` and `INSERT` types are allowed, other query types are not supported.

### Patterns

Patterns work in the following manner: when a query addressing the database is checked, each `pattern` (if any is detected) is parsed alongside with the incoming query. Parsing extracts the `where` node, tables, columns and values from the body of the rule. If the rule and the query have matching nodes, the tables are checked. If matches for tables are detected, columns are checked. When separate columns match, a decision to block (through blacklist) or to allow (through whitelist) the query is made.

Query type restriction applies: only the `SELECT` type is allowed. The rest of the queries are still not supported. 

#### Supported patterns
This is a work-in-progress area, the list is a subject of fixes and updates.

- `%%VALUE%%` represents literal value (string, binary, number, boolean).

  Currently supported only in comparisons to literal expressions: `where <exact_field> = %%VALUE%%`, `where <exact_field> > %%VALUE%%`, `where <exact_field> >= %%VALUE%%`.
   
  | pattern |
  | ------- |
  | `SELECT a from t where ID = %%VALUE%%` |


  | matching queries |
  | --------------- |
  | `SELECT a FROM t WHERE ID = '123'`<br/> `SELECT a FROM t WHERE ID = 35` |


  | non-matching queries |
  | --------------- |
  | `SELECT a, b FROM t WHERE ID = '123'`<br/> `SELECT a FROM anothertable WHERE ID = '123`<br/> `SELECT a FROM t WHERE ID > '123` |

- `%%WHERE%%` represents one or more expressions after `WHERE` statement.
   
  | pattern |
  | ------- |
  | `SELECT users FROM company %%WHERE%%` |


  | matching queries |
  | --------------- |
  | `SELECT users FROM company WHERE title = 'engineer'`<br/> `SELECT users FROM company WHERE AGE IN ( 25, 27 )`<br/> `SELECT users FROM company WHERE NAME LIKE 'Pa%'`<br/> `SELECT users FROM company WHERE A=(SELECT age FROM company WHERE salary > 65000 limit 1) and B=(SELECT age FROM company123 WHERE salary > 1000 limit 1)` |


  | non-matching queries |
  | --------------- |
  | `SELECT users, cats FROM company WHERE a = 'someValue'`<br/> `SELECT age FROM company4 WHERE age IS NULL` <br/> `SELECT users FROM company4 INNER JOIN (SELECT age FROM company WHERE id = 1) AS t ON t.id=another_table.id WHERE AGE NOT IN (25, 27)` |

- `%%COLUMN%%` represents a column expression after `SELECT` statement.
   
  | pattern |
  | ------- |
  | `SELECT %%COLUMN%%, %%COLUMN%% FROM company` |


  | matching queries |
  | --------------- |
  | `SELECT users, cats FROM company`<br/> `SELECT a, b FROM t WHERE ID = '123'` |


  | non-matching queries |
  | --------------- |
  | `SELECT users FROM company`<br/> `SELECT users, cats, chameleons FROM company` <br/> `SELECT users, cats, chameleons FROM company`<br/>`SELECT users, cats FROM zoo` |

- `%%SELECT%%` represents a whole `SELECT` expression.
   
  | pattern |
  | ------- |
  | `%%SELECT%%` |


  | matching queries |
  | --------------- |
  | `SELECT users, cats FROM company`<br/> `SELECT dogs, chameleons FROM company`<br/>`SELECT SUM(Salary) FROM Employee WHERE Emp_Age < 30` |


  | non-matching queries |
  | --------------- |
  | `INSERT INTO SalesStaff3 (StaffID, FullNameTbl) VALUES (X, M);`<br/> `CREATE DATABASE stories` <br/> `DROP TABLE users` |

This list is constantly updating with handy configuration examples. Please see the examples we are using for integration testing in [tests/acra-censor_configs](https://github.com/cossacklabs/acra/tree/master/tests/acra-censor_configs) and AcraCensor's [unit tests](https://github.com/cossacklabs/acra/blob/master/acra-censor/acra-censor_test.go). We will also appreciate your questions and [Pull Requests](https://github.com/cossacklabs/acra/pulls).

## Unparseable queries

Sometimes AcraCensor can't parse some particular SQL queries. It's potentially dangerous to send these queries to the database so AcraCensor blocks "unparseable" queries by default. 

However, setting the configuration flag `ignore_parse_error` to `true` will push AcraCensor to ignore "unparseable" queries and send them to the database. Otherwise, all such queries should be added to the QueryIgnore `Queries` manually.

By default `ignore_parse_error` is `false` (check [configs/acra-censor.example.yaml](https://github.com/cossacklabs/acra/blob/master/configs/acra-censor.example.yaml)).

## QueryCapture

The QueryCapture logger is a part of AcraCensor, it registers all the queries that pass through AcraServer and marks them as restricted when necessary (by default, all the queries are marked as "allowed"). The specially marked queries can then be passed to the existing processors (the whitelist and the blacklist) and you can set your own query management policy. In other words, you can log all unique queries, and then use this log as an input to whitelist/blacklist configurations.

To activate QueryCapture logger, you need to create AcraCensor configuration file (see the example [`configs/acra-censor.example.yaml`](https://github.com/cossacklabs/acra/blob/master/configs/acra-censor.example.yaml)), define `query_capture` as handler, and set path to the log file in a similar manner (AcraCensor will create a log file on its own)).

```
handler: query_capture
filepath: <path_to_file>
```

Don't forget to enable AcraCensor: set path to `acra-censor.yaml` in the [AcraServer configuration file](https://github.com/cossacklabs/acra/blob/master/configs/acra-server.yaml).

Exact values from query_capture log is being replaced for security purposes:

```
{"raw_query":"commit","_blacklisted_by_web_config":false}
{"raw_query":"update pg_settings set setting = :replaced1 where name = :replaced2","_blacklisted_by_web_config":false}
{"raw_query":"select data from test where id = :replaced1","_blacklisted_by_web_config":false}
```
    

| :warning: Another reminder! This documentation is for Acra v0.82.0. For the latest documentation, example projects, tutorials, demos, and additional materials please visit [Cossack Labs Documentation Server](https://docs.cossacklabs.com/products/acra/).  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|