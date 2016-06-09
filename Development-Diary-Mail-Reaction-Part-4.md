# Development Diary - Mail-Reaction Part 4

In this part we will replace out settings-JSON with the [dataStore-API](https://github.com/Server-Eye/bucket-collector/wiki/DataStore-API) and create the scheme-json for the [Settings-Scheme-API](https://github.com/Server-Eye/bucket-collector/wiki/Settings-Scheme-API).

## Step 1: Using dataStore

As we already have all the settings in a single JSON-file, we can copy this file into the reaction-data-dir (`/src/reaction-data`) which is used by the dataStore. Renaming our file like our reaction is recommended, so we rename our file to `mail.json`.

It is important to note that if you build the electron-app or use a `gulp-clean` this file will be deleted, so the information has to be input by the user again. Settings that are always the same should not be in this file, these should remain in a seperate JSON-file in your reaction's directory.

To load our settings via the dataStore, we can use the API described [here](https://github.com/Server-Eye/bucket-collector/wiki/DataStore-API).

In our case, the function-calls would be as follows:

```javascript
var _settings = require('../dataStore').reactions('mail'); //require the mail-reactions-dataStore

var settings = _settings.get(); //get the currently active settings (our JSON)
```

We can now either require the dataStore in every module we need our settings or simply hand down the `_settings`-object. In the mail-reaction I decided to do the latter but in the end, it is up tp you.

## Step 2: Write Settings-Scheme-JSON

In this step we will write a scheme-JSON for our reaction, which will be used by the [Settings-Scheme-API](https://github.com/Server-Eye/bucket-collector/wiki/Settings-Scheme-API) to generate a UI for the user to input data.

This scheme-JSON has to be located in the `/src/lib/scheme`-directory an has to be named like our reaction. In our concrete example, our reaction is called `mail` so our scheme-JSON has to be named `mail.json`.

The structure of the scheme-JSON is documented [here](https://github.com/Server-Eye/bucket-collector/wiki/Settings-Scheme-API). We simply simply take the exaples from the documentation and edit them for our needs. It is important, that the name-attribute in your dataSets (in the scheme-JSON) match the attributenames in your settings/dataStore-file. The finished file for the mail-reaction can be found in the `/src/lib/scheme`-folder.

Special attention is needed for our `cases` and `action`-attribute. These options have a select-input which requires a data from our reaction to work (see "Accessing reaction-data" in the [Settings-Scheme-API documentation](https://github.com/Server-Eye/bucket-collector/wiki/Settings-Scheme-API))

## Step 3: Supply reaction-data

To supply data from our reaction, we need to define a method in our reaction's main-file which resolves with the needed data. We will take a look at the actions-dataSet in our scheme-json:

```javascript
...
{
        "caption": "Actiontype",
        "displayName": "action",
        "name": "action", //has to match our settings-attribute
        "helpText": "Select if you want to send mails or debug your mailtemplate. In debug-mode, mails are written into the template-folder.",
        "type": "select",
        "dataType": "string",
        "required": true,
        "multiple": false,
        "data": {
            "source": "reaction",
            "method": "getActions", //name of the method to call
            "displayValue": "name", //attribute to display in UI
            "dataValue": "action"   //attribute to set in settings
        }
    }
...
```

In the case of the actions-dataSet in our scheme-json, we need to define a method `getActions` in our main-file which resolves with all possible actions:

```javascript
function getActions() {
    var deferred = Q.defer();

    deferred.resolve([{
        action: "mail",
        name: "Send mail"
    }, {
        action: "debug",
        name: "DEBUG mailtemplates"
    }]);

    return deferred.promise;
}

(function($) {
    $.getCases = getCases; //Export dataFunction
    $.getActions = getActions; //Export dataFunction
    $.react = react;
})(exports);
```

You can test this method by starting the bucket-collector and calling `http://127.0.0.1:8080/reaction/mail/getActions` in your browser.

After implementing the `getCases`-function (which is in large parts the same) we are done with our reaction.

After testing the final reaction, you can use the gulp-task `build` via `gulp build` from the root-directory to build a standalone-bucket-collector-app which includes your new reaction. If you want your reaction to be available for others you can create a pull-request.