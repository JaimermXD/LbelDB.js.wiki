## `addC(col)`

Add a new column or columns to local memory.

| Parameter | Type | Optional | Default | Description |
|:-:|:-:|:-:|:-:|:-:|
| col | `string` or `string[]` | ❌ | _none_ | Name or names of the column or columns to add. |

**Returns**: `void`

**Example**:
```js
const ldb = require("lbeldb");

ldb.init();
ldb.create(["user", "age", "employed"]);

ldb.addR(["Jaime", 28, false]); // Row (0): [10001, "Jaime", 28, false]
ldb.addC("email"); // Labels: ["id", "user", "age", "employed", "email"], Row 0: [10001, "Jaime", 28, false, ""]
```