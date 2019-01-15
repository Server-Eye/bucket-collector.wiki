# Autotask-Reaction

This reaction tries to create or update an autotask-ticket. Additional configuration is required to use the autotask-reaction. All of this reaction's settings are saved in `/reaction-data/autotask.json`.

## 1. Configuration of autotask

First, log into autotask and add a user-defined-field called `ServerEyeStateID` with the type `Text (single line)` to the ticket-entity. You can follow [these](https://support.netserve365.com/help/Content/AdminSetup/SiteSetup/UDFadd.htm) instructions to do so. This field is used by the bucket-collector to identify the corrsponding server-eye agent/container-state with the autotask ticket.

## 2. Add configuration data

All required data can be added via the ui. Click the `reaction settings`-button to open the configuration interface. Additionally, the interface opens automatically if you change the generall settings.

### Username and password

Insert the username and password of the autotask-user you want the bucket-collector to use to create and update tickets into the corresponding fields.
It is recommended that you create a specific user for the bucket-collector, named `Server-Eye` for example. This user needs the right to create and update tickets.

After entering username and password, hit the save-button at the bottom. This will enable the loading of the autotask-customers in the select-fields below.

### Autotask default-customer

Select the autotask-customer you want the bucket-collector to default to. All tickets, whose server-eye-customer does not correspond to a autotask-customer will be created for this customer. It is recommended to create a specific customer for this purpose (called Server-Eye-Tickets for example). If the select-field is empty, make sure to enter correct login-data into the corresponding fields above and hit the save-button. After selecting a default-customer, do not forget to hit select and save your settings for changes to take effect. 

### Server-Eye Autotask customer-matching

Select a Server-Eye-customer and the corresponding autotask-customer, then hit the add-button. Notifications from this SE-customer will then generate tickets for the selected autotask-customer. If there is no match for an Server-Eye-customer, the default-customer selected above will be used to create the ticket in autotask. Do not forget to save your settings for changes to take effect.