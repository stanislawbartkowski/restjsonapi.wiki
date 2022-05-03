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

## Button description

https://github.com/stanislawbartkowski/restjsonapi/wiki/Button-description

Properties: id, icon, props

## Action description

| Attribute | Format | Default | Action
| --- | --- | ---- | ---- |
| listdef? | String, the dialog format | (no dialog) | Modal dialog defined by *listdef* is popping up.

### listdef

Defines the modal dialog coming up. The *listdef* describes the dialog format.

### Example

```YAML
header :
  toolbar:
    - id: ADD
      props:
         type: primary
      listdef: testtable_add
```
