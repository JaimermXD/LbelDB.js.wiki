## `addR(row)`

Add a new row to local memory. Missing array elements will default to an empty string.

| Parameter | Type | Optional | Default | Description |
|:-:|:-:|:-:|:-:|:-:|
| row | `Array` | ❌ | _none_ | Row data. |

**Returns**: `void`

**Examples**:
```js
ldb.addR(["Jaime", "Redondo", "Gras"]); // Add row with values "Jaime", "Redondo" and "Gras"

ldb.addR(["Jaime"]); // Add row with values "Jaime", "" and "" (two values were missing)
```