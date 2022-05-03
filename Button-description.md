# Summary

Defines the button to be displayed.

https://ant.design/components/button/

https://ant.design/components/button/#API


# Format


| Attribute | Format | Default | Description
| ------- | ---------- | ----------- | --------- |
| id | string | () | Button identified, some *id* are predefined
| icon | string | if standard *id* is used, the default icon is assigned | Assigns the *icon* property of the button. Only several predefined icons name can be used here 
| props | PropsType | (no props) Additional property assigned to icon 

# Attribute description

## id

| id | icon |
| --- | --- |
| ADD | (add icon) 
| ACCEPT | (accept icon)
| CANCEL | (cancel icon)
| DEL | (delete icon)
| UPDATE | (update icon)

## icon

https://github.com/stanislawbartkowski/restjsonapi/blob/main/ts/icons.tsx

## props

https://ant.design/components/button/#API

The following properties were tested

| Attribute | Value | Description 
| --- | --- | --- |
| type | ghost \| dashed \| link \| text \| default | The shape of the button

## Example

```YAML
header :
  toolbar:
    - id: ADD
      props:
         type: primary
      listdef: testtable_add
```