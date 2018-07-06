# AcraCensor

## AcraCensor — Acra’s firewall

> Note: AcraCensor currently only supports MySQL. The support for PostgreSQL is coming soon!   

AcraCensor is a separate firewall module for Acra. It can be found in [acra/acra-censor](https://github.com/cossacklabs/acra/tree/master/acra-censor) in the folder structure of the [Acra GitHub repository](https://github.com/cossacklabs/acra/). The main interface of AcraCensor is called `AcraCensorInterface` and its implementation is called `AcraCensor`. AcraCensor works as a part of AcraServer. 

To start AcraCensor, you need to set path to Censor's configuration file using `--acracensor_config_file` parameter in [`acra-server.yaml` configuration](https://github.com/cossacklabs/acra/blob/master/configs/acra-server.yaml). The [acra/configs](https://github.com/cossacklabs/acra/tree/master/configs) folder stores an example of the configuration settings for a firewall created based on the security policy – [`configs/acra-censor.example.yaml`](https://github.com/cossacklabs/acra/blob/master/configs/acra-censor.example.yaml). You can use this example config as a template for your own, using the database of your choice.

Refer to [AcraServer](https://github.com/cossacklabs/acra/wiki/How-AcraServer-works) documentation page if you have problems with passing configuration parameters.

## Whitelist and blacklist

There are two basic settings types for AcraCensor: 
- The **whitelist**, which allows something and restricts/forbids everything else and 
- The **blacklist**, which allows everything and forbids something specific.    

For each list, there the settings available that regulate:
- Queries, 
- Tables,
- Rules.

You can setup the whitelist and the blacklist separately or simultaneously. 
The order of priority for the lists is defined by their order in the configuration file.
Priority of work for one of the lists is the following: `queries`, followed by `tables`, followed by `rules`. 

### Queries 
Queries work in the following manner: the queries that are addressed to the database are alternately checked (lines are compared) for matching the queries that the firewall needs to block. If there is a match, the query that addresses the database is blocked and a corresponding error is returned (if it’s AcraCensor’s blacklist at work) or the query is allowed through (if it matches a record in the whitelist of AcraCensor).     
    
There are no restrictions for the query types (`select`, `insert`, `union`, etc.).

### Tables

Tables work in the following manner: names of tables are alternately extracted from the queries that address the database and each table is compared with the list of tables contained in the firewall. If a matching table is detected, the query is blocked and the corresponding error is returned (if it is AcraCensor’s blacklist at work) or allowed (if it matches a record in the whitelist of AcraCensor).    

There is a restriction for query types: only `select` and `insert` types are allowed, other query types are not supported.

### Rules

Rules work in the following manner: when a query addressing the database is checked, each `rule` (if any is detected) is parsed alongside with the incoming query. Parsing extracts the `where` node, tables, and columns from the body of the rule. If the rule and the query have matching nodes, the tables are checked. If matches for tables are detected, columns are checked. When separate columns match, a decision to block (through blacklist) or to allow (through whitelist) the query is made.

Query type restriction applies: only the `SELECT` type is allowed. The rest of the queries are still not supported. 

## Unparseable queries

Sometimes AcraCensor can't parse particular SQL queries. The `Tables` and `Rules` blocking rules in the Blacklist and Whitelist will block all the unsupported queries. It's potentially dangerous to send these queries to the database, so AcraCensor blocks "unparseable" queries by default. 

However, setting the configuration flag `ignore_parse_error` to `true` will push AcraServer to ignore "unparseable" queries and send them to the database. Otherwise, all such queries should be added to the Whitelist `Queries` manually.

By default `ignore_parse_error` is `false` (check [configs/acra-censor.example.yaml](https://github.com/cossacklabs/acra/blob/master/configs/acra-censor.example.yaml)).

## QueryCapture

The QueryCapture logger is part of AcraCensor, it registers all the queries that pass through AcraServer and mark them as restricted, when necessary (by default, all the queries are marked as "allowed"). The specially marked queries can be next passed to the existing processors (the whitelist and the blacklist) and you can set your own query management policy. In other words, you can log all unique queries, and then use this log as input to whitelist/blacklist configurations.
To activate QueryCapture logger you should create AcraCensor configuration file (see example [`configs/acra-censor.example.yaml`](https://github.com/cossacklabs/acra/blob/master/configs/acra-censor.example.yaml)), define `query_capture` as handler, and set path to log file like this (AcraCensor will create log file itself)).

```
handler: query_capture
filepath: <path_to_file>
```

Don't forget to enable AcraCensor: set path to `acra-censor.yaml` in the [AcraServer configuration file](https://github.com/cossacklabs/acra/blob/master/configs/acra-server.yaml).
