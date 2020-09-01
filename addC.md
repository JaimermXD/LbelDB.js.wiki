## `addC(col)`

Add a new column or columns to local memory.

| Parameter | Type | Optional | Default | Description |
|:-:|:-:|:-:|:-:|:-:|
| col | `string` or `string[]` | ❌ | _none_ | Name or names of the column or columns to add. |

**Returns**: `void`

**Examples**:
```js
ldb.addC("email"); // Create "email" column

ldb.addC(["email", "password"]); // Create "email" and "password" columns.
```