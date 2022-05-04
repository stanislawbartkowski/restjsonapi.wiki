# Summary

Describes the dialog form allowing entering the data and performing actions

https://ant.design/components/form/

# TForm

| Attribute | Format | Default | Description
| --- | ---- | --- | --- |
| fields | List of TField | mandatory | List of fields
| formprops | Additional props applied to the form | (no additional props)
| buttons | List of ButtonAction | (mandatory) | List of buttons


# TField

## Properties

| Property | Format | Default | Description
| --- | ---- | --- | --- |
| field | string | (mandatory) | Field identifier
| fieldtype | FIELDTYPE | string | https://github.com/stanislawbartkowski/restjsonapi/wiki/Field-Column-type-and-value-type#columnfield-type
| coltitle? | string \| FormMessage | If not defined, *field* is used as label identifier | Field label, localized string
| addstyle?: AddStyle | CSS props | (no additional props) 
| props? | PropsType |
| iprops? | PropsType |

## props 

https://ant.design/components/form/#Form.Item

Properties applied to the particular form field. Allows specifying validation rules.

Useful properties

Useful properties
| Property | Value | Default | Description
| ---- | ---- | ---- | --- | 
| required | true/false | false | Marks field as *required*. Important: this property impacts only the visual effect, it does not enforce the rule
| rules | Validation rules | (no rules) | Validation rules applied to the field

## rules

### Format

https://ant.design/components/form/#Rule

Specifies the validation rules applied to the field.

| Property | Format | Description
| ---- | ----- | ----- |
| required | true/false | The field does not contain empty value

### Example, required

```yaml
fields:
  - field: customernumber
    props:
      required: true
      rules: 
      - required: true
```
Explanation:
  * **props required: true** it is not the rule, it impacts only the visual effect
  * **rules required: true** when submitted and the field is empty, the error message *field is required* is displayed
 



# buttons

https://github.com/stanislawbartkowski/restjsonapi/wiki/Button-description

# formprops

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