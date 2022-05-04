# Summary

Describes the dialog form allowing entering the data and performing actions

https://ant.design/components/form/

# TForm

| Attribute | Format | Default | Description
| --- | ---- | --- | --- |
| fields | List of TField | mandatory | List of fields
| formprops | Additional props applied to the form | (no additional props)
| buttons | List of ButtonAction | (mandatory) | List of buttons

## props

https://ant.design/components/form/#API

# TField

| Attribute | Format | Default | Description
| --- | ---- | --- | --- |
| field | string | (mandatory) | Field identifier
| fieldtype | FIELDTYPE | string | https://github.com/stanislawbartkowski/restjsonapi/wiki/Field-Column-type-and-value-type#columnfield-type
| coltitle? | string \| FormMessage | If not defined, *field* is used as label identifier | Field label, localized string
| addstyle?: AddStyle | CSS props | (no additional props) 
| props? | PropsType |
| iprops? | PropsType |

## buttons

https://github.com/stanislawbartkowski/restjsonapi/wiki/Button-description

## formprops

Additional properties applied to the form

https://ant.design/components/form/#API

Useful properties
| Property | Value | Description
| ---- | ---- | ---- |
| labelCol | number | Defines space occupied by labels

Example:
```
  fields: 
...
  buttons:
....
formpros:
   labelCol:
     span: 10
```