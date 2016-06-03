# Reaction-API

A reaction is the action taken for each received bucket-message. All reactions are located in the `./src/lib/reactiontypes`-directory and loaded when the bucket-collector is started. Each file in the `reactiontypes`-directory represents one reaction with the same name. Additional files have to be placed in a subfolder if a reaction has more than one file.

## Structure

Every reaction exports at least one function named `react`. This function is called for every bucket-message received from the bucket-collector and gets the received message as an argument. Examples for these messages can be found in the `./src/debug/bucketmessages`-directory.

The react-function returns a Q-promise (see [Q](https://github.com/kriskowal/q)) which should ALWAYS be resolved with the given message object. Before resolving the promise, set the `error`-property to `true` or `false` (boolean) and the `response`-property of the message.

If `error` is set to `true`, the bucket-collector treats the reaction as failed and will try to react the message again (depending on the set configuration of retires) or add the message to the list of failed messages. The data in the `response`-property will be displayed in the UI for failed messages.

If `error` is set to `false`, the bucket-collector treats the message as successfully reacted and will not perform any more actions for the reaction.

## Example
 The following sourcecode is a barebones react-function which calls the function `something` with the given message and sets `message.error` and `message.response` depending on the result.

```javascript
// Require the Q-module
var Q = require('q');

/**
 * This function does `something`.
 * 
 * @param {object} message
 * @returns {promise}
 */
function react(message) {
    var deferred = Q.defer();

    var error = something(message);

    if (error) {
        message.error = false;
        message.response = "EVERYTHING WENT OK";
        deferred.resolve(message);
    } else {
        message.error = true;
        message.response = "SOME ERROR HAPPENED";
        deferred.resolve(message);
    }

    return deferred.promise;
}

/**
 * Exports the react-function
 */
(function($) {
    $.react = react;
})(exports);
```
