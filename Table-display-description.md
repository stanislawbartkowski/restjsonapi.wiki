# General

It describes the 'yaml' data format to deliver and display tables

## RestTableParam

Describes the REST/API calls to deliver the data and the display description

| Key        | Type           | Default| Description  | Example
| ------------- |-------------| -----| --- | ------ |
| list? |  string | | REST/API to deliver data, maps to 'yaml' file in *restdir* directory, can contain path | |
| params? | (no params) | Record<string, FieldValue> | URL query parameters for *list* REST/API call | params: { id: 5} => maps to ?id=5
| listdef? | If not defined, *list* is used | string | REST/API call to fetch table view description. Maps to 'yaml' file in *listdef* directory
| vars? | TRow | | Additional parameters passed to the table, its meaning depends on the context
| restaction? | string | | Internal
| method? | HTTPMETHOD | GET |  HTTP method for 'list' call. Possible values: GET/PUT/POST/DELETE.
| upload? | boolean | false | If *true*, the data is uploaded to the server side. Valid only for PUT/POST/DELETE
| component? | string | | Name of the custom component

## ModalListProps

### Description

Parameters added when *RestTableParam* is used as *Modal*, not from the main menu.

| Key        | Type           | Description
| ------------- |-------------| --- | 
| visible | boolean  | (internal)
| closeModal | TCloseFunction  | (internal)
| props | PropsType | Additional properties applied to ModalWindow component hosting the table
| formprops | PropsType | Additional properties applied to form ModalWindow

### props

https://ant.design/components/modal/#API

The following property keys can be used here

| Key | Type |Default | Description 
| --- | --- | --- | --- |
| centered | boolean | false | The windows is displayed in the centre of the screen
| closable | boolean | true | Close icon (x) is accessible
| mask | boolean | true | The screen outside modal is masked
| maskClosable | boolean | (here false) | The dialog is closed automatically when mask is clicked
| width | string\|number | 1000 | The width of the dialog, can be also a percentage

Example
```
 props: 
   width: 70%
```  
Example: RestTableParam return from JS method
```JS
    localeactions : function(row) {
        return [{ message: 'rozliczenie', vars: row, component:"rozliczenielokalu", props: {width: "70%" }} ]   
    }
```

## ColumnList

### Format
It describes the table view layout.

| Key        | Type           | Default| Description  | Example
| ------------- |-------------| -----| --- | ------ |
| rowkey? | number\|string | (no rowkey) | The 'key' parameter for table rendering
| header? | TShowDetails | (no header) | The table header, only for *modal*, the header is not displayed when the table is launched from left menu. The table header contains more detailed information about the table and the action toolbar.
| headertitle | FormMessage | The title of the table. 
| columns | TColumns[] | | The columns description
| cards?  | TColumn[] | | The data is displayed as 'Card'
| extendable? | TAction | (no expansion) | Table row expansion
| summary? | TSummary | (no summary) | Footer with summary |
| nopaging? | boolean\|number | false | If *true*, the paging footer is not displayed. If *number*, the pagination footer is displayed only if the number of rows is greater than *number*. The *number* is also a page size.
| nofilter? | boolean | false | if *true*, there is no *filter* entry in the columns header, overwrites the *nofilter* property in the column description
| nosortr? | boolean | false | if *true*, there is no *sort* button in the columns header, overwrites the *nosort* property in the column description
| props? | PropsType | | Table properties
| pageSize? | number | 20 | Page size. It is overwritten by  *nopaging* property

### props

https://ant.design/components/table/#API

The following property keys can be used here

| Key | Type |Default | Description 
| --- | --- | --- | --- |
| bordered | boolean | false | Whether to table borders
| showHeader | boolean | true | Whether to show header
| size | default|middle|small | here small | The size

Example:
```
props:
   bordered: true  

```

Page size, pagination<br>

No pagination
```
pagination: true
```

Pagination footer only displayed if number of rows greater than 10

```
pagination: 10
```
### headertitle, the table title

If not defined, the table does not have a title. The title is defined as *FormMessage*.

Example<br>

Static header, the localized text

```YAML
headertitle:
  message: listofunits  
```
Localized strings.<br>
```YAML
  ...
  listofunits: List of units
```

Dynamic header, using JS script.

```YAML
  headertitle:
    js: W.makeheader
..
js: js
```
```JS
var W = {
   makeheader : function(row,vars) {
      return { message: "departmentsinunits",  params:[vars.unitname]  }
   }
```
Localized string
```YAML

  departmentsinunits: Departments in unit {0}

```
### Extendable, nested table

https://ant.design/components/table/#components-table-demo-nested-table

Allows expand a row and provide more details about the row. For instance: a list of items of the order.

The *extendable* can be static data (not useful here) or a dynamic JS function. The value of *extendable* is another *RestTableParam* data.

Dynamic *extendable*.
```
extendable: 
  jsclick: JS.getexpandorders
```

```JS
  getexpandorders: function (row) {
    return { list: "orderdetails", params: { ordernumber: row.ordernumber } };
  },
````

orderdetails.yaml
```YAML
proc: SQL
action: > 
  with O as (select ordernumber,productcode,quantityordered,priceeach,orderlinenumber from orderdetails
  join orders using(ordernumber) ) select O.*,products.productname  from O join products using(productcode) 
  where ordernumber=? order by orderlinenumber

pars:
  - name: ordernumber
    type: int
```
## header, the table header

TShowDetails









