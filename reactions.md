## reactions

A reaction describes the action taken when a new server-eye notification-message is received from the bucket-api. The current version contains reactions for the tanss and autotask-system as well as a reaction to generate mails. It is possible to develop your own reaction. Informations on how to do so can be found [here](https://github.com/Server-Eye/bucket-collector/wiki/development).

### autotask

This reaction tries to create or update tickets in an autotask-system with the information from the notification-messages. Further information can be found [here](https://github.com/Server-Eye/bucket-collector/wiki/autotask).

### tanss

This reaction tries to create or update tickets in a tanss-system with the information from the notification-messages. Further information can be found [here](https://github.com/Server-Eye/bucket-collector/wiki/tanss).

### mail

This reaction tries to create and send mails with the information from the notification-messages. It is possible to supply a custom handlebars-template to alter the appereance of the generated mail.
Further information can be found [here](https://github.com/Server-Eye/bucket-collector/wiki/mail).