## General

This page describes the format to display a single column in the table

## Column/Field type

| Field name | Description
| --- | ---- |
| number | JSon number and right aligned |
| string | JSon string |
| date | JSon string as a date, format: YYYY-MM-DD
| boolean | JSon boolean, true/false
| money | JSon number always displayed having two digits after decimal point and right aligned


## TColumn description

| Key        | Type           | Default| Description 
| ------------- |-------------| -----| --- | 
| field | string | mandatory |  Column identifier in the source data 
| fieldtype? | FIELDTYPE | string | 
| coltitle? | string |  field |The column title as localized string. If not provided, *field* is used as localized string
| addstyle? | AddStyle
| props? | PropsType
| showdetails? | ShowDetails \| boolean
| ident? | string |
| value? | ColumnValue | Column custom value 
| tags? | TTags
| actions? | TActions
| nofilter? | boolean
| nosort? | boolean
| badge?: | TBadge | | 
| sum? | boolean  
| props? | PropsType | | Additional properties 

## fieldtype 

https://github.com/stanislawbartkowski/restjsonapi/wiki/Misc-formats#columnfield-type

Additional action applied when specified

| fieldtype | Action
| --- | ---- |
| date | In the column *Search* popup, DatePicker is used
| money | Always is displayed as aligned to right margin
| number | InputNumber is used in the *Search* popup


## props, TColumn , PropsType

Additional properties<br>

https://ant.design/components/table/#Column

Some useful values

| Attribute | Value | Default | Description
| ---- | ---- | ---- |  --- |
| align | left|right|center | left | Align, for some fieldtype (number, money) is changed to the right

Example:
```
  - field: customernumber
    fieldtype: number
    props:
      align: left
```





## bagde, TBagde

https://ant.design/components/badge/

| Attributes | Type | Description
| --- | ------ | ---- |
| js? | string | Dynamic badge specification. If specified, the JS action is called and the result is expected in TBadge format.
| title | FormMessage | (not working) Badge title
| props | PropsType | Bagde properties https://ant.design/components/badge/#API


Example:
Add badge *error* if the balance is less than 0.

```YAML
columns:
   - field: balance
     fieldtype: money
     badge:
       js: W.balancebadge
```
```JS
    balancebadge: function(row) {
        if (row.balance < 0) 
        return { 
            props: { status: 'error' } 
        }
        return {}
    }
```



## value, ColumnValue

Provides custom value for a column.

| Attribute | Type | Description |
|---- | ---- | ---- |
| js? | JS function | Dynamic value, JS function is expected to return ColumnValue format
| value? | FieldValue | The value
| FormMessage | | Custom value as localized string

Example:<br>
There are two columns in the source data: f_debit and f_credit. We want to add a third column with the balance.

```YAML
columns:
  - field: f_debit
    fieldtype: money
  - field: f_credit
    fieldtype: money
  - field: balance
    fieldtype: money
    value: 
      js: W.calcbalance
```
```JS
  calcbalance: function(row) {
    return { value: (row.f_debit?row.f_debit:0) - (row.f_credit?row.f_credit:0) }
```

Static text, probably not useful, JS script not used
```YAML
columns:
   - field: address
     value:
       value: 10 Downing Street
```
## actions, Action column 
     
### Description
Specifies a column with actions related to a particular row like drilling down to details, removing or modifying an item.

###TActions

| Attribute | Value | Default | Description 
| ---- | ----- | ------ | -----
| dropdown? | true/false | false | If true, the actions are presented as dropdown menu. Otherwise, as a list of link button
| actions? | List of TAction | no actions for this row | List of actions available. If list is empty, not actions
| js | Dynamic list of actions | (static) | List of TAction

### TAction, describes a single action

| Attribute | Value | Default | Description
| ---- | ---- | ----- | ---- |
| ... | FormMessage | mandatory | The action label, text
| ... | RestTableParam | (no table) | The result of the action is another RestTableParam displayed in the modal window
| props | PropsType | (no props) | Additional props assigned to modal windows https://ant.design/components/modal/

For example, a list of products of the product line

```YAML
   - field : actions
     actions:
       js : JS.getproductlineaction
```

Explanation:
* **field: actions**  *actions* describe the column title. *coltitle* property can be added to define a different column name
 
```JS
  getproductlineaction: function(row) {
     return { actions: [ 
         { 
             message: 'products', 
             list: 'productlineproducts', 
             params: { productline : row.productline },  
             props: { width: "70%" }  } 
        ] 
      }
  }
```
Explanation: 
  * **actions: [ ... ]** List of actions. List can be empty or undefined
  * **message: 'products'** FormMessage, the action label
  * **list: 'productlineproducts'** RestTableParam, in the modal windows *productlineproducts* table is displayed
  * **params: { productline : row.productline }** Parameters to *productlineproducts* REST/API call
  * **props: { width: "70%" }** Additional properties applied to modal windows
<br>

* props, modal window properties

https://ant.design/components/modal/

Useful properties
| Attribute | Value | Default | Description |
| --- | --- | --- | --- | --- |
| width | string \| number | 520 | The width of the window, pixels or percentage