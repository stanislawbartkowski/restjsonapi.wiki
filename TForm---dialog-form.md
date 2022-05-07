# Summary

Describes the dialog form allowing entering the data and performing actions

https://ant.design/components/form/

# TForm

| Attribute | Format | Default | Description
| --- | ---- | --- | --- |
| fields | List of TField | mandatory | List of fields
| formprops | Additional props applied to the form | (no additional props)
| buttons | List of ButtonAction | mandatory, a list of actions to be executed using the data | List of buttons

## buttons

## fields

List of *TField* available in the dialog form. A single TField describes a single field.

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
| Property | Value | Default | Description
| ---- | ---- | ---- | --- | 
| required | true/false | false | Marks field as *required*. Important: this property impacts only the visual effect, it does not enforce the rule
| rules | Validation rules | (no rules) | Validation rules applied to the field
| radio | 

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

## Format 

https://github.com/stanislawbartkowski/restjsonapi/wiki/Button-description

Properties: id, icon and props defines the visual effect of the button

| Property | Format | Default | Description
| ---- | ----- | ----- | ----- |
| validate | true/false | false | Activates validation rules for all fields. If any of the validation rules fail, the action is not performed
| restaction | string | (no action) | Perform the REST/API action and waits for the result
| method | PUT\|GET\|POST\|DELETE | GET | HTTTP method used for REST/API call.
| upload | true/false | false | It true, the data entered in the form are send to the server as JSON file. Does not work with GET HTTP method
| confirm | true/false | false | Additional confirmation question "Are you sure" is displayed. It is recommended for risky actions like deleting something

## Example

```YAML
buttons: 
  - id: PRINT
    validate: true
    restaction: testtable_submit
    method: POST 
    upload: true
    confirm: true
    props:
       type: primary
```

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