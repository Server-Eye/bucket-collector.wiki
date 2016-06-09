# Development Diary - Mail-Reaction Part 1

This text describes the development-process of the mail-reaction. The final version of this reaction can be found in `/src/lib/reactiontypes/`.

## Step 1: Testprograms and necessary data

The first step when developing a new reaction is to write a testprogram that does the core-operation of the reaction (in our case, sending a mail). A short google search leads to the [nodemailer](https://nodemailer.com/)-module: a Node.js-module which does exacly what we need (sending mails). This short edit of the example found on the nodemailer-website shows how to send mails in Node.JS:

```javascript
var nodemailer = require('nodemailer');

// create reusable transporter object using the default SMTP transport
var transporter = nodemailer.createTransport({
        host: "somesmtp-server",
        auth: {
            user: "username",
            pass: "password"
        }
    });

// setup e-mail data with unicode symbols
var mailOptions = {
    from: '"Fred Foo 👥" <foo@blurdybloop.com>', // sender address
    to: 'bar@blurdybloop.com, baz@blurdybloop.com', // list of receivers
    subject: 'GENERATED FROM BUCKET-MESSAGE', // Subject line
    text: 'GENERATED FROM BUCKET-MESSAGE', // plaintext body
    html: 'GENERATED FROM BUCKET-MESSAGE' // html body
};

// send mail with defined transport object
transporter.sendMail(mailOptions, function(error, info){
    if(error){
        return console.log(error);
    }
    console.log('Message sent: ' + info.response);
});
```

From this example we learn not just how to send mails but also which data we need to do so:
* SMTP-server-address
* Username and password
* Sourceaddress
* Targetaddresses
* Subjecttext*
* Mailtext as text and HTML*

The entries marked with * are datafields we have to generate from the data in the bucket-message. This will be our next step. The remaining datafields have to be given by the user. In the first phase we can use a JSON-file to save and load these. Later we want to use the [DataStore-API](https://github.com/Server-Eye/bucket-collector/wiki/DataStore-API) together with the [Settings-Scheme-API](https://github.com/Server-Eye/bucket-collector/wiki/Settings-Scheme-API) to give the user an UI to supply this data for our reaction.

## Step 2: Bucket-Messages and Template-parsing

As mentioned above, subject- and mail-text/html have to be generated using the data from the bucket-messages. Examples of these messages can be found in `/src/debug/bucketmessages`. We can use templates to generate the text-html from the bucket-messages. As [handlebars](http://handlebarsjs.com/) is already used in the [autotask-reaction](https://github.com/Server-Eye/bucket-collector/wiki/autotask) and does exacly what we need, we can reuse it here. A short example of the usage of handlebars follows here:

```javascript
var templateString = fromFile; //load the templatefile
var template = Handlebars.compile(templateString); //compile template

var resultString = template(bucketMessage); //parse template
```

To save and load our templates later in the bucket-collector we can use the [Config-API](https://github.com/Server-Eye/bucket-collector/wiki/Config-API) `templateDir`. This directory is located in `/src/templates` and makes it easier for the user if he wants to edit our mailtemplate.

## Step 3: Writing the reaction

As we noe know how to process the data and perform our reaction we can start writing the actual reaction. First we take the basereaction from the [Reactions-API](https://github.com/Server-Eye/bucket-collector/wiki/Reaction-API) and save it as `mail.js` in the reactionDir (`\src\reactiontypes`) and add our examplecode there. This makes our reaction selectable in the general settings menu in the UI. Because we use the `nodemailer`-module, which was not part of the bucket-collector before, we need to add it. This can be done by running `npm install --save nodemailer` in the `/src`-directory. The options `--save` adds nodemailer as a dependency for the bucket-collector which will make it automatically install when runnging `npm install` later.

As described above, we can use the templateDir from the [Config-API](https://github.com/Server-Eye/bucket-collector/wiki/Config-API) to save and load our templates. To test our reaction we can use the startup-command `node node.js -t` to start the bucket-collector in test-mode which takes the debugmessages from `/src/debug/bucketmessages` and tries to perform the selected reaction.

The base of the reaction is now runnable, however there are still some parts missing:

* Debug-mode for templates (see [here](https://github.com/Server-Eye/bucket-collector/wiki/Development-Diary---Mail-Reaction-Part-2))
* Selection of mails to send (only error messages or all messages?) (see [here](https://github.com/Server-Eye/bucket-collector/wiki/Development-Diary---Mail-Reaction-Part-3))
* UI to input configuration-data (currently in JSON-file) (see [here](https://github.com/Server-Eye/bucket-collector/wiki/Development-Diary---Mail-Reaction-Part-4))
