# DataStore-API

The `dataStore`-module, located in `./src/lib/dataStore.js`, can be used to get and set the configurationdata of reactions. Settings given via the settingsUI are saved there. The files of the `dataStore`-module are located in the `./src/lib/reaction-data`-directory.

## Usage

The `dataStore`-module has a `reactions` method which is called with the reactionname as an argument and returns a getter and setter for the data of the given reaction.

## Example

```javascript
//Require dataStore and get the getter- and setter-functions for `myReaction`
var myReactionData = require('PATHTODATASTOREJS').reactions('myReaction');

//set reactionData
myReactionData.set({
    foo: "bar"
});

//get reactionData
var data = myReactionData.get();

//logs { foo: "bar" }
console.log(data);
```