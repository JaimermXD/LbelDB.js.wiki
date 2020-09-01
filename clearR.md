## `clearR(inx)`

Delete the row or rows at the specified index or indices from local memory.

| Parameter | Type | Optional | Default | Description |
|:-:|:-:|:-:|:-:|:-:|
| inx | `number` or `number[]` | ❌ | _none_ | Index or indices of the row or rows to delete. |

**Returns**: `void`

**Examples**:
```js
ldb.clearR(3); // Delete row at index 3

ldb.clearR([2, 5]); // Delete rows at indices 2 and 5
```