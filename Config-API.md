# Config-API

The base-configuration of the bucket-collector can be accessed via the config-module located in `./src/lib/config.js`. This file should not be edited.

The config-module exports an object called `config` which contains the following information:

* `reactionDir`: Absolute path to the `reactiontypes`-directory.
* `reactionDataDir`: Absolute path to the `reaction-data`-directory. Should not be used, use the dataStore-API instead.
* `templateDir`: Absolute path to the `templates`-directory. All templates used by reactions should be loaded from there.
* `debugDir`: Absolure path to the `debug`-directory.

## Example

```javascript
//load config-module
var config = require(`PATHTOCONFIGJS`).config;

//Access templateDir-attribute
var templateDir = config.templateDir;
```