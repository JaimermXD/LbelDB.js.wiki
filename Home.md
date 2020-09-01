# LbelDB.js

[![License: Unlicense](https://img.shields.io/badge/license-Unlicense-green.svg)](http://unlicense.org/)

[![NPM](https://nodei.co/npm/lbeldb.png)](https://nodei.co/npm/lbeldb/)

Welcome to the LbelDB.js documentation!

This is the Home page, where you can see how to install the package, an example on how to use it, information about contributing to its development and the license it is released under.

## Installation

```sh
$ npm install lbeldb
```

## Usage

```js
const ldb = require("lbeldb");

ldb.init();
ldb.create(["name", "email", "employed"]);

ldb.addR(["Jaime", "jairegra@gmail.com", false]);
ldb.addR(["Rithul", "untenseunjury@gmail.com", false]);

ldb.store();

ldb.retrieve();

ldb.view();
```

## Contributing

Pull requests are welcome. For major changes, open an issue first to discuss what you would like to change.

Please make sure to update tests appropriately.

## License

Released under the [Unlicense](https://choosealicense.com/licenses/unlicense/) license.