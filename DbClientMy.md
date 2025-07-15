`DbClientMy` is a [DbClient](https://github.com/do-/node-doix-db/wiki/DbClient) descendant for [MariaDB](https://mariadb.org/): a wrapper above [mariadb](https://www.npmjs.com/package/mariadb) for using in `doix` [Job](https://github.com/do-/node-doix/wiki/Job)s.

# `OK_Packet` handling

To date, the only `DbClientMy`'s extra feature compared to the base class [DbClient](https://github.com/do-/node-doix-db/wiki/DbClient) is to remove the  special [`OK_Packet`](https://mariadb.com/docs/server/clients-and-utilities/server-client-software/client-libraries/clientserver-protocol/4-server-response-packets/ok_packet) coming from MariaDB at the end of a record set as if it was the last record, into the [`call`](https://github.com/do-/node-doix-db/wiki/DbCall)'s property named `okPacket`.

So you can access it, if necessary, this way:

```js
  const recordSet = await db.getArray ('CALL mySelectingProcedure (?, ?)', [arg1, arg2])

  const {affectedRows, insertId, warningStatus} = recordSet [Symbol.for ('call')].okPacket
```