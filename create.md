## `create(label)`

Create a label or labels in local memory. To be called along with `init()`.

| Parameter | Type | Optional | Default | Description |
|:-:|:-:|:-:|:-:|:-:|
| label | `string` or `string[]` | ❌ | _none_ | The name or names of the label or labels to create. |

**Returns**: `void`

**Examples**:
```js
ldb.create("name"); // Create "name" label

ldb.create(["name", "age", "likes pizza"]); // Create "name", "age" and "likes pizza" labels. (Is the last one really necessary?)
```