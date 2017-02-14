# Poison records

Poison records is a first of many database self-defense features planned for Acra. The goal of poison records is simple: help Acra detect situations where adversary dumps databases/tables via `SELECT *`. 

The idea is this: in normal environment, users never query all records will full-scan requests, and their selects are filtered by certain WHERE clauses. If this is your case, poison records are for you. Poison record is a flawed AcraStruct, encrypted with a special zone key. This design ensures that matching happens on cryptographic layer, but without significant computational expenses.

## How to use poison records

## Some notes