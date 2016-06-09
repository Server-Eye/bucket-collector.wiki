# Development Diary - Mail-Reaction Part 2

In this part, we will add a debug-mode for the mailtemplates to our mail-reaction.

## Step 0.5: Divide and conquer

As it currently stands, all of our program-logic is located in a single file (`/src/lib/reactiontypes/mail.js`) which makes it hard to maintain and update our code. We will now split our file into multiple subfiles, each handling a specific part of our reaction. All of these files will be located in a subdirectory of the `reactiontypes`-dir:

`/src/lib/reactiontypes/mail`

In our case, a splitting into the following files is useful:
* `sendMail.js`:
    exports a single function which takes the bucket-message and sends a mail using the helperfunctions below.
* `helper/transport.js`:
    creates the transport-object of nodemailer and returns it.
* `helper/mailOptions.js`:
    creates the mailOptions-object used to send mails.
* `helper/parser.js`:
    loads all templates and parses them with the given bucket-message.

This seperation can be seen in the current version of the bucket-collector in `/src/lib/reactiontypes/mail`.

## Step 1: Adding a debug-option

As setting the mail-reaction into debug-mode to test the templates is something not just a developer but also the user might do, we need to implement a debug-switch which need to be accessible to the user. We can do this by using our settings-JSON which is currently used to store our reaction-settings. This file will later be replaced via the [DataStore-API](https://github.com/Server-Eye/bucket-collector/wiki/DataStore-API) and the [Settings-Scheme-API](https://github.com/Server-Eye/bucket-collector/wiki/Settings-Scheme-API). This makes the settings accessible for the user in a UI.

In the settings-JSON we can add a field `action` which we set to `debug` (for debug) or `mail` (for sendMail). We create a `debug.js`-file in the reactionDir's `/mail`-directory in which we implement our debug-code. In our reaction's mainfile we can load this file as follows (where settings is our settings.json):

```javascript
var actions = {
    'mail': require('./mail/sendMail')(_settings),
    'debug': require('./mail/debug')(_settings)
};

/**
 * Reacts the given message by reactiontype and selected action in settings.
 * Adds the received response to the given message object and sets the message-objects error-property.
 * Always resolves with the given message-object.
 * 
 * @param {object} message
 * @returns {promise}
 */
function react(message) {
    var deferred = Q.defer();

    if (settings.action && actions[settings.action]) { //check if actions excists
        console.log("MAIL: starting action " + settings.action);
        actions[settings.action](message).then(function(res) { //call debug or sendMail
            message.error = res.error;
            message.response = res.response;
            console.log("MAIL: finished action " + settings.action);
            deferred.resolve(message);
        });
    } else {
        message.error = true;
        message.response = "NO ACTION SELECTED IN MAILCONFIG";
        deferred.resolve(message);
    }

    return deferred.promise;
}
```

To make this work we need our debug-code to use the same API as our sendMail-code.

## Step 2: Implementing debug

This step is fairly simple, as we can reuse the helpers we created in step 0.5. We simply load the mailOptions-helper which generates the full mail-Object. This object contains the parsed subject-, mailtext- and mailhtml-template which we can then write into a file for the user to see.
The code that does this can be found in the `/src/lib/reactiontypes/mail/debug.js`-file.

With this part completed, the remaining parts are as follows: 

* Selection of mails to send (only error messages or all messages?) (see [here](https://github.com/Server-Eye/bucket-collector/wiki/Development-Diary---Mail-Reaction-Part-3))
* UI to input configuration-data (currently in JSON-file) (see [here](https://github.com/Server-Eye/bucket-collector/wiki/Development-Diary---Mail-Reaction-Part-4))