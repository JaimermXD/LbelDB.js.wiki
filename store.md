## `store()`

Store the data from local memory in the database, clearing it.

**Returns**: `void`

**Example**:
```js
const ldb = require("lbeldb");

ldb.init();
ldb.create(["user", "age", "employed"]); // Labels: ["id", "user", "age", "employed"]

ldb.addR(["Jaime", 28, false]); // Rows: [ [10001, "Jaime", 28, false] ]

ldb.store(); // Labels: [], Rows: []

/*
dbs.lbel:
id
user
age
employed

dat.lbel:
10001
Jaime
28
false
*/
```