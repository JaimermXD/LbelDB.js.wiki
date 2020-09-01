## `returnC(inx)`

Return certain column or columns from local memory.

| Parameter | Type | Optional | Default | Description |
|:-:|:-:|:-:|:-:|:-:|
| inx | `number` or `number[]` | ❌ | _none_ | Index or indices of the column or columns to return. |

**Returns**: `Array` or `Array[]` - Column or columns data.

**Example**:
```js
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

const ldb = require("lbeldb");

ldb.retrieve(); // Labels: ["id", "user", "age", "employed"], Rows: [ ["10001", "Jaime", "28", "false"] ]

console.log(ldb.returnC([0, 1, 2])); // Output: [ ["id", "10001" ], [ "user", "Jaime" ], [ "age", "28"] ]
```