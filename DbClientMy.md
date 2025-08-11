`DbClientMy` is a [DbClient](https://github.com/do-/node-doix-db/wiki/DbClient) descendant for [MariaDB](https://mariadb.org/): a wrapper above [mariadb](https://www.npmjs.com/package/mariadb) for using in `doix` [Job](https://github.com/do-/node-doix/wiki/Job)s.

# `OK_Packet` handling

The [mariadb](https://www.npmjs.com/package/mariadb) driver has a somewhat bizarre feature: when calling a stored procedure with a `SELECT` to output, it appends an extra [`OK_Packet`](https://mariadb.com/docs/server/clients-and-utilities/server-client-software/client-libraries/clientserver-protocol/4-server-response-packets/ok_packet) at the end of the record set, as if it was the last record, but with a surprise structure.

Having detected such an object, `DbClientMy` filters it out the sequence of records, and stores into the current [`call`](https://github.com/do-/node-doix-db/wiki/DbCall) context as a property named `.okPacket`.

So you can access it, if necessary, via the result's `[Symbol.for ('call')]` property:

```js
  const recordSet = await db.getArray ('CALL mySelectingProcedure (?, ?)', [arg1, arg2])

  const {affectedRows, insertId, warningStatus} = recordSet [Symbol.for ('call')].okPacket
```

# Methods
## `do (q, p, options)`

In addition to the [overridden method](https://github.com/do-/node-doix-db/wiki/DbClient#do-q-p-options):
* for array-of-array `p`, invokes the [`.batch`](https://mariadb.com/docs/connectors/mariadb-connector-nodejs/connector-nodejs-promise-api#connection.batch-sql-values-promise) method;

* otherwise, invokes 
  * [`.query`](https://mariadb.com/docs/connectors/mariadb-connector-nodejs/connector-nodejs-promise-api#connection.query-sql-values-greater-than-promise) for `CREATE ...` / `DROP ...` statements;
  * [`.execute`](https://mariadb.com/docs/connectors/mariadb-connector-nodejs/connector-nodejs-promise-api#connection.execute-sql-values-promise) for all other.