## `clearC(inx)`

Delete the column or columns at the specified index or indices from local memory.

| Parameter | Type | Optional | Default | Description |
|:-:|:-:|:-:|:-:|:-:|
| inx | `number` or `number[]` | ❌ | _none_ | Index or indices of the column or columns to delete. |

**Returns**: `void`

**Examples**:
```js
ldb.clearC(0); // Delete column at index 0

ldb.clearC([0, 1, 4]); // Delete columns at indices 0, 1 and 4
```