## `updateRi(inxR, inxI, item)`

Update a single item of certain row in local memory.

| Parameter | Type | Optional | Default | Description |
|:-:|:-:|:-:|:-:|:-:|
| inxR | `number` | ❌ | _none_ | Index of the row to access. |
| inxI | `number` | ❌ | _none_ | Index of the item to update. |
| item | `*` | ❌ | _none_ | New item data. |

**Returns**: `void`

**Examples**:
```js
ldb.updateRi(2, 0, "Rick"); // Change the item at index 0 in the row at index 2 to "Rick"

ldb.updateRi(2, 1, "Rick"); // Change the item at index 1 in the row at index 2 to "Astley"
```