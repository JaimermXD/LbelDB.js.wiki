## `sortC(inx, [reverse=false])`

Sort out certain column using a natural sort algorithm.

| Parameter | Type | Optional | Default | Description |
|:-:|:-:|:-:|:-:|:-:|
| inx | `number` | ❌ | _none_ | Index of the column to sort out. |
| reverse | `boolean` | ✔️ | `false` | Whether to sort out the column in reverse order or not. |

**Returns**: `void`

**Example**:
```js
ldb.sortC(0); // Sort out the column at index 0
```