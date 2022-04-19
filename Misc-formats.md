# Description
This page describes different common formats

# FormMessage, message description

## Description

There are two ways to specify the string. 
* Static, without using *js* method. Specify *message* or *messagedirect* (not recommended)
* Dynamic, through *js* JS call. The JS call should return FormMessage structure. As a parameter to JS call, the current row is passed

## Format

| Key        | Type   | Description  | 
| ------------- |---------------- | ------ |
| messagedirect? | string\|number | Not recommended, string is directly used without localization
| message? | string | Localized string, key to the localized table
| params? | string[] | Additional parameters for localized string, should be set in *js* proc. Parameters are applied from left to right
| js? | JS | Call to JS method to dynamically specify FormMessage 

## Example

### Direct message
```
  messagedirect: Hello, I'm direct
```
Not localized  'Hello, I'm direct' string is used
### Localized message
```
  message: hello
```

The localized string table.
```
  pl:
   hello: Cześć, to ja

  en:
   hello: Hello, I'm here
```

Depending on the locale, either 'Cześć, to ja' or 'Hello, I'm here' string is used

### Dynamic message
```
 js: J.getmessage
```
```JS
  var J = {
    getmessage: function(row) {
       return { message: 'whoami', params:[row.name] }
```  
String table
```
  en: 
...
    whoami: I'm {0}
    
```
The string 'I\'m John' is created.

# Column/Field type

| Field name | Description
| --- | ---- |
| number | JSON number |
| string | JSON string |
| date | JSON string as a date, format: YYYY-MM-DD
| boolean | JSON boolean, true/false
| money | JSON number always displayed having two digits after decimal point

# FieldValue

> FieldValue = string | number | boolean | undefined;

| Value | Description
| --- | ---- |
| string | JSON string |
| number | JSON number
| boolean | JSON boolean, true/false
| undefined | JSON undefined

# RestTableParam

Used to describe table to display

| Parameter | Type | Default | Description
| --- | ---- | ---- | ---- |
| list | string | (mandatory in most cases) | REST/API request in *restdir* directory to bring back data
| params? | [string|FieldValue | (no params) | Parameters for REST/API *list* call 
| listdef? | string | *list*if not defined | The table CO
| vars? | [string|FieldValue] | ( Additional parameters
| restaction? | string | | Depends on context
| method? | GET, PUT, POST, DELETE | GET 
| upload? | boolean true/false | false | Only for PUT, POST and DELETE method, uploads *row/vars* together with the call
| component? | string | | Use internally defined component

