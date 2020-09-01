## `returnR(inx)`

Return certain row or rows from local memory.

| Parameter | Type | Optional | Default | Description |
|:-:|:-:|:-:|:-:|:-:|
| inx | `number` or `number[]` | ❌ | _none_ | Index or indices of the row or rows to return. |

**Returns**: `Array` or `Array[]` - Row or rows data.

**Examples**:
```js
console.log(ldb.returnR(0)); // [2, 3, 5, 7, 11, 13, 17]

console.log(ldb.returnR([0, 4])); // [ [2, 3, 5, 7, 11, 13, 17], [0, 1, 1, 2, 3, 5, 8] ]
```