## `addR(row)`

Add a new row to local memory. Missing array elements will default to an empty string.

| Parameter | Type | Optional | Default | Description |
|:-:|:-:|:-:|:-:|:-:|
| row | `Array` | ❌ | _none_ | Row data. |

**Returns**: `void`

**Example**:
```js
const ldb = require("lbeldb");

ldb.init();
ldb.create(["user", "age", "employed"]); // Labels: ["id", "user", "age", "employed"]

ldb.addR(["Jaime", 28, false]); // Rows: [ [10001, "Jaime", 28, false] ]
ldb.addR(["Matt", 13, false]); // Rows: [ [10001, "Jaime", 28, false], [10002, "Matt", 13, false] ]
ldb.addR(["Natasha", 45, true]); // Rows: [ [10001, "Jaime", 28, false], [10002, "Matt", 13, false], [10003, "Natasha", 45, true] ]
```