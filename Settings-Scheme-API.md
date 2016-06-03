# Settings-Scheme-API

The settings-scheme-API is used if you want the user to input additional configuration-data for your reaction. If you want to use static settings you can simply create a settings-file in the subfolder of your reaction and do not have to use this API.

## Usage

To use the settings-scheme-API for your reaction, create a JSON-file named like your reaction in the `./src/scheme`-directory. The bucket-collector will use this file to generate a user-interface for the user to input the required data. The input data can be accessed in your reaction using the [DataStore-API](https://github.com/Server-Eye/bucket-collector/wiki/DataStore-API). 

## Structure

Each scheme-file needs to have the following two attributes:
* `helpURL`
    Contains an URL with information to your reaction
* `dataSets`
    Contains an array of objects, where each object describes an inputelement on the generated user-interface.

## dataSets

There ara three different types of dataSets, each generating a different type of inputfield for the user. These types are described below.

### input

Generates a simple input-field for the user. The resulting data in the dataStore-API is either a string or an array of strings (if the multiple-option is set to true). Valid options for this dataSet are:

```javascript
{
    "displayName": "Name of the inputfield",
    "caption": "Caption of the inputfield",
    "name": "Name of the resulting data in the dataStore",
    "helpText": "Helptext for the user",
    "helpHtml": "Helptext in html, do not use together with helpText-option"
    "default": "defaultvalue of the input",
    "type": "input",
    "inputtype": "text|password",
    "dataType": "string|number",
    "required": true|false,
    "multiple": true|false
}
```

### select

Generates a select-field for the user. The resulting data in the dataStore-API is either a String or an array of strings (if the multiple-option is set to true). Valid options for this dataSet are:

```javascript
{
    "displayName": "Name of the inputfield",
    "caption": "Caption of the inputfield",
    "name": "Name of the resulting data in the dataStore",
    "helpText": "Helptext for the user",
    "helpHtml": "Helptext in html, do not use together with helpText-option"
    "type": "select",
    "dataType": "number|string",
    "required": true|false,
    "multiple": true|false,
    "data": {
        //SEE Accessing reaction-data
    }
}
```

### assignment

Generates two assignment-field for the user. This dataSet generates two inputfield which can be of different type (input and select) and have different attributes. The example below shows an assignment field with a select- and an input-field. The resulting data in the dataStore-API is either an object containing two or multiple assigned values. Valid options for this dataSet are:

```javascript
{
    "displayName": "Name of the inputfield",
    "caption": "Caption of the inputfield",
    "name": "Name of the resulting data in the dataStore",
    "helpText": "Helptext for the user",
    "helpHtml": "Helptext in html, do not use together with helpText-option"
    "type": "assignment",
    "multiple": true|false,
    "required": true|false,
    "dataType": "object",
    "data": [{
        "type": "select",
        "source": "SEE Accessing reaction-data",
        "method": "SEE Accessing reaction-data",
        "displayName": "Server-Eye customer",
        "displayValue": "SEE Accessing reaction-data",
        "description": "Description for the user.",
        "dataValue": "SEE Accessing reaction-data"
    }, {
        "type": "input",
        "default": "Defaultvalue",
        "helpText": "Helptext for the user",
        "helpHtml": "Helptext in html, do not use together with helpText-option"
        "displayName": "Name of the inputfield",
        "inputtype": "text|password",
        "description": "Description for the user"
    }]
}
```

## Accessing reaction-data

If you want the user to select from data supplied by your reaction or the server-eye-API further steps are required.

### Reaction-data

To access data from your reaction, your reaction needs to export a method to access this data in form of an array of objects. You can take the mail-reaction as a simple example:

```javascript
//dataFunction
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
    $.getCases = getCases;
    $.getActions = getActions; //Export dataFunction
    $.react = react;
})(exports);
```

To access this data you would need to set the following fields in your schemefile:

```javascript
{
    "caption": "Actiontype",
    "displayName": "action",
    "name": "action",
    "type": "select",
    "dataType": "string",
    "required": true,
    "multiple": false,
    "data": {
        "source": "reaction", //reaction, to access data of your reaction
        "method": "getActions", //name of the method to call
        "displayValue": "name", //name of the attribute to display in the UI
        "dataValue": "action" //name of the attribute to set in your file
    }
}
```

### Accessing Server-Eye-data

Currently there is only one function to access Server-Eye-data which resolves with a list of all customers of the user. To access this functionality you can use the following options:

```javascript
{
    "caption": "Server-Eye-Customer",
    "displayName": "customer",
    "name": "seCustomerID",
    "type": "select",
    "dataType": "string",
    "required": true,
    "multiple": false,
    "data": {
        "source": "SE",
        "method": "getCustomers",
        "displayValue": "companyName",
        "dataValue": "cId"
    }
}
```

## Example

The following example generates a userinterface with two inputboxes, one for ann username and one for a password:

```javascript
{
    "helpURL": "http//www.yourhelpsite.de",
    "dataSets": [{
        "displayName": "Username",
        "caption": "username",
        "name": "usernameattr",
        "helpText": "The user, which the bucket-collector will use.",
        "default": "someone@something.com",
        "type": "input",
        "inputtype": "text",
        "dataType": "string",
        "required": true
    }, {
        "displayName": "Password",
        "caption": "password",
        "name": "passwordattr",
        "helpText": "The password of the user given above.",
        "type": "input",
        "inputtype": "password",
        "dataType": "string",
        "required": true
    }]
}
```

The data in the dataStore for this file would have the following form:
```javascript
{
    "usernameattr": "inputdata from the user for the username-field",
    "passwordattr": "inputdata from the user for the password-field"
}
```
