`DbLangMy` is a class containing a collection of methods for generating/transforming SQL statements to be executed by a MariaDB server.

Methods of this class have no access to any database on their own, they deal with command texts only.

An instance of `DbLangMy` or its descendant is available as `.lang` property of each [DbClientMy](DbClientMy) object.

# Methods

## `genRoutineArgFull` 
For a given [DbRoutineParameter](https://github.com/do-/node-doix-db/wiki/DbRoutineParameter), returns its `${mode} ${qName} ${type}` to be interpolated into a `CREATE FUNCTION` / `CREATE PROCEDURE` statement.

## `genReCreate (dbObject)`
For a given [DbObject](https://github.com/do-/node-doix-db/wiki/DbObject), returns the `CREATE OR REPLACE` statement or the like, asserting its existence in 
the database. 

## `genReCreateView (dbView)`
For a given [DbView](https://github.com/do-/node-doix-db/wiki/DbView), returns the corresponding `CREATE OR REPLACE` statement.

## `genReCreateFunction (dbFunction)`
For a given [DbFunction](https://github.com/do-/node-doix-db/wiki/DbFunction), returns the corresponding `CREATE OR REPLACE` statement.

## `genReCreateProcedure (dbProcedure)`
For a given [DbProcedure](https://github.com/do-/node-doix-db/wiki/DbProcedure), returns the corresponding `CREATE OR REPLACE` statement.

## `genReCreateTriggers (dbTable)`
For a given [DbTable](https://github.com/do-/node-doix-db/wiki/DbTable), this iterator scans through all its `CREATE OR REPLACE TRIGGER` statements.

## `quoteName`
Quotes the given `name` with backticks.
