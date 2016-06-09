# Development Diary - Mail-Reaction Part 3

In this part we will add the option to select which mails the bucket-collector should send. Possible options should be:

* `ERROR`: Send error-reports.
* `OK`: Send ok-reports.
* `HINT`: Send hints created for an error.
* `PRIVATEHINT`: Send hints which were created using the private-flag.
* or a combination of the above.

## Step 1: Adding case-option

As with the debug-option, we can simply use our settings-JSON which will later be replaced to make the settings accessible to the user. In this case we can add a field `cases` which is an array containing strings, which represent the options described above. Contains the array the options-string, then a mail should be sent for this case.
For example, if cases is set as follows, only error- and ok-mails should be sent:

```javascript
"cases" : [
    "ERROR",
    "OK"
]
```

## Step 2: Implementing case-option

As switching for cases is not neccessary in debug-mode, we can implement our case-logic in the sendMail-module (`/src/lib/reactiontypes/mail/sendMail.js`). 

Our first step to do so, is write a function which checks the bucketmessage-Object to determine the messagetype. This is neccessary because the bucketmessage-Object only seperated between `STATE` and `HINT`-messages which is not enough for our case. A function which does what we need looks like this:

```javascript
/**
 * Returns the messagetype of the given bucketmessage.
 * 
 * @param {object} bucketmessage
 * @returns {String}
 */
function checkMessagetype(bucketmessage) {
    if (bucketmessage == "STATE") {
        if (bucketmessage.state.error) {
            return "ERROR";
        } else {
            return "OK";
        }
    }

    if (bucketmessage == "HINT") {
        if (bucketmessage.note.private) {
            return "PRIVATEHINT";
        } else {
            return "HINT";
        }
    }

    return "UNKNOWNTYPE";
}
```

This function returns the case-string of the message. We can now check if out cases-array contains this string. This check can be implemented using the JS-Array function `indexOf` which returns -1 if the array does not contain the given object/string:

```javascript
var messagetype = checkMessagetype(bucketmessage);

if (settings.cases && (settings.cases.indexOf(messagetype) >= 0)) {
    //send Mail
} else {
    //do not send mail
}
```
If this is the case, we need to send a mail. If not, we simply resolve the function (with an ok).

With this part completed, the remaining parts are as follows:

* UI to input configuration-data (currently in JSON-file) (see [here](https://github.com/Server-Eye/bucket-collector/wiki/Development-Diary---Mail-Reaction-Part-4))