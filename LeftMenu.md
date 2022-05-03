# Summary

Describes the left menu and the action triggered by the menu

# Format 

menu : List of \<menu definition\>

\<menu definition\> : \<single menu\> | \<submenu\>

# Single menu item

https://ant.design/components/menu/#MenuItemType

| Attribute | Format | Default | Description
| ----- | ----- | ----- | ----- |
| id | string, menu identifier and the id of the menu label | mandatory | 
| icon | icon connected with the menu item | default icon | Specifies an icon displayed together with the menu

icon: https://github.com/stanislawbartkowski/restjsonapi/blob/main/ts/icons.tsx

# Menu action

RestTableParam

https://github.com/stanislawbartkowski/restjsonapi/wiki/Table-display-description#resttableparam

| Attribute | Description
| ---- | ------ |
| list | Display the table. *list* defines the REST/API call
| listdef | If not present, the *list* is used. Defines the format of the table

# Submenu

| Attribute | Format | Description
| ----- | ----- |  ---- |
| title | String is, submenu title | Marks the beginning of the submenu
| menus | List of \< single menu \> | Defines the submenu content

# Example

```YAML
menu:
  - id: customers
    icon: useroutlines
  - id: productlines
  - id: products
  - id: employees
    list: employee
    icon: useroutlines
  - id: offices
  - id: orders
  - id: payments
  - id: testable
  - title: reports
    menus:
    - id: printcustomers
```
