## `updateR(inx, row)`

Update certain row in local memory. Missing array elements will default to an empty string.

| Parameter | Type | Optional | Default | Description |
|:-:|:-:|:-:|:-:|:-:|
| inx | `number` | ❌ | _none_ | Index of the row to update. |
| row | `Array` | ❌ | _none_ | New row data. |

**Returns**: `void`

**Examples**:
```js
ldb.updateR(0, ["hello", "there", "general", "kenobi"]); // Now the row at index 0 has the values "hello", "there", "general" and "kenobi"

ldb.updateR(0, ["hello", "there", "general"]); // But now it has the values "hello", "there", "general" and "" (one value was missing)
```