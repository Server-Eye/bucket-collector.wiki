# Mail-Reaction

This reaction tries to generate and send customized mails from bucket-messages. Additional configuration is required to use the mail-reaction.

## Add configuration data

All required data can be added via the ui. Click the `reaction settings`-button to open the configuration interface. Additionally, the interface opens automatically if you change the general settings.

### Actiontype

Select the actiontype you want to use. The two possible options are as follows

* Send mail
    
    Uses the templates from `./templates/mail` to generate and send mails with the options given below.
* DEBUG mailtemplates
    
    Uses the templates from `./templates/mail` to generate mails. Writes the mail-text, -html and -subject to `./debug` You can use this option together with the startup-flag `-t` to test your mailtemplates.

### Send mail for

Select in which case you want to send mails. The possible options are as follows

* Error-Messages
    
    An Error-Message is triggered if a Server-Eye sensor reports an error.
* OK-Messages

    An OK-Message is triggered if a Server-Eye sensor reports a resolved error.

* Public-Hint-Messages

    A Public-Hint-Message is triggered if a Server-Eye user creates a new public hint for a sensor.

* Private-Hint-Messages

    A Private-Hint-Message is triggered if a Server-Eye user creates a new private hint for a sensor.

### Mailserver, Username and Password

Input the address of the smtp-server which the bucket-collector should use to send mails. Additionally input the username and the password of the user you want the bucket-collector to use.

### Sender

Input the sender-address you want the bucket-collector to use. You can use the same address as the user given above or use something in the line of `noreply@something.com`.

### Recipient addresses

Add one or multiple recipient addresses for the generated mails. If you do not add any addresses, the address of the bucketowner will be used.

### BCC addresses

Add one or multiple addresses to be set as the BCC for generated mails. This can be useful to keep track of all mails sent by the bucket-collector. If you do not add any addresses, no bcc will be set.

## Customize mail-templates

If you do not want to use the defaulttemplates to generate your mails you can edit these templates to fit your needs. All mailtemplates are located in `./templates/mail`. The folder `state` contains the templates used for state-messages (error- and ok-messages). The folder `hint` contains the templates used for hint-messages. Each of the two folders contains three files:

* `subject.txt`
    contains the template used to generate the subject of the mail.
* `hint/state.txt`
    contains the template used to generate the messagetext of the mail.
* `hint/state.html`
    contains the template used to generate the messagehtml of the mail.

All of these templates are [handlebars](http://handlebarsjs.com/)-templates which means you can use all handlebars-template-functions. These templates are parsed with the information of the bucketmessages (examplemessages are located in `./debug/bucketmessages`).

### Example

You want the subject of your state-mails to be **State "agentname": "statemessage"**.

Start by looking at the examplemessages in `./debug/bucketmessages`. These contain the data that is available for you to use in your templates. There you can see that "agentname" is located in `agent.name` and "statemessage" is located in `state.message`. These databindings are available in the template.

To change the subject of your state-mails you need to edit the `subject.txt` located in `./templates/state/`. 

You use databindings in a template to access data. These databindings have the form `{{DATABINDING}}`.

Your finished template looks like this:

`State {{agent.name}}: {{state.message}}`