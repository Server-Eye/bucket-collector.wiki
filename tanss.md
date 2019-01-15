# Tanss-Reaction

This reaction tries to create or update a tanss-ticket. 
Additional data is required to use the tanss-reaction.
All of this reaction's settings are saved in `reaction-data/tanss.json`.

All required data can be added via the ui. Click the reaction settings-button to open the configuration interface. Additionally, the interface opens automatically if you change the generall settings.

## Tanss-URL

Insert the url you use to access your tanss into the corresponding field. Your URL should look like this: `https://tanss.something.de`. Do not forget to save your settings for changes to take effect.

## Matching Server-Eye-customers with Tanss-Api-Keys

Select the Server-Eye-customer and insert the corresponding Api-Key. These keys have to be created manually in your tanss. Follow [these](https://servereye.freshdesk.com/support/solutions/articles/14000077991-anbindung-server-eye-an-tanss-via-bucket-collector) instructions to do so.
Hit the add-button before continuing with the next customer to add your changes to the list below. Do not forget to save  your changes.

**Attention:** The bucket-collector can not create or add tickets for Server-Eye-customers without a matching Api-Key.