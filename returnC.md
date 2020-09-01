## `returnC(inx)`

Return certain column or columns from local memory.

| Parameter | Type | Optional | Default | Description |
|:-:|:-:|:-:|:-:|:-:|
| inx | `number` or `number[]` | ❌ | _none_ | Index or indices of the column or columns to return. |

**Returns**: `Array` or `Array[]` - Column or columns data.

**Examples**:
```js
console.log(ldb.returnC(1)); // ["label1", 1, 2]

console.log(ldb.returnC([1, 2, 3])); // [ ["label1", 1, 4], ["label2", 2, 5], ["label3", 3, 6] ]
```