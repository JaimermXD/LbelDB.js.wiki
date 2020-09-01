## `clearC(inx)`

Delete the column or columns at the specified index or indices from local memory.

| Parameter | Type | Optional | Default | Description |
|:-:|:-:|:-:|:-:|:-:|
| inx | `number` or `number[]` | ❌ | _none_ | Index or indices of the column or columns to delete. |

**Returns**: `void`

**Examples**:
```js
const ldb = require("lbeldb");

ldb.init();
ldb.create(["user", "age", "employed"]);

ldb.addR(["Jaime", 28, false]); // Row (0): [10001, "Jaime", 28, false]

ldb.clearC([1, 2]); // Labels: ["id", "user"], Row 0: [10001, "Jaime"]
```