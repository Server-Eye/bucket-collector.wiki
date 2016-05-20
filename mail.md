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