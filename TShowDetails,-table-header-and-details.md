# Summary

https://ant.design/components/page-header/

This feature describes the table header and details drawer for row description

Important: while calling JS function, different values are passed as *row* and *vars* arguments. For row description, the *row* parameter is the row values. In the table header for modal dialogs, the *vars* parameter contains the values from the calling row.

# TShowDetails

| Attribute | Format | Default | Description
| --- | ----- | ----- | ---- |
| title? | FormMessage | (no title) | The title in header section
| props? | PropsType | (no props) | Additional properties passed to the widget
| toolbar? | TableToolBar | (no toolbar) | Additional action s
| collist? | ColumnList | (no details section) | Details content

# title

https://ant.design/components/page-header/#API

The header title. 

# props

https://ant.design/components/page-header/#API

# collist

https://ant.design/components/descriptions/#API

Header content. Defined as https://github.com/stanislawbartkowski/restjsonapi/wiki/Table-display-description#columnlist.<br>
The *TColumn* describes *DescriptionItem*

# toolbar

# Summary

List of *ButtonAction*. In *PageHeader* https://ant.design/components/page-header/#API fills the *extra* area.<br>

## Button format

A single *ButtonAction* describes the button and the action performed after clicking.

https://ant.design/components/button/#API

| Attribute | Format | Default | Description
| ------- | ---------- | ----------- | --------- |
| id | string | () | Button identified, some *id* are predefined
| icon | string | if standard *id* is used, the default icon is assigned | Assigns the *icon* property of the button. Only several predefined icons name can be used here 
| props | PropsType | (no props) Additional property assigned to icon 

### id

| id | icon |
| --- | --- |
| ADD | (add icon) 
| ACCEPT | (accept icon)
| CANCEL | (cancel icon)
| DEL | (delete icon)
| UPDATE | (update icon)

### icon

https://github.com/stanislawbartkowski/restjsonapi/blob/main/ts/icons.tsx

### props

https://ant.design/components/button/#API

The following properties were tested

| Attribute | Value | Description 
| --- | --- | --- |
| type | ghost \| dashed \| link \| text \| default | The shape of the button

### Example

```YAML
header :
  toolbar:
    - id: ADD
      props:
         type: primary
      listdef: testtable_add
```
## Action part

Specifies action related to the button

### listdef

Defines the modal dialog coming up





