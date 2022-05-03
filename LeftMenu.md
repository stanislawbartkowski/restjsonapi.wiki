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

* *list* Triggers the table. If *listdef* is not specified then *list* is used as the table definition.
* *listdef* If *list* is not specified, the dialog format is displayed

If neither *list* nor *listdef* is defined, then the table is displayed and *id* is used as REST/API call and table definition.

| Attribute | Description
| ---- | ------ |
| list | Display the table. *list* defines the REST/API call,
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

After clicking the *customers* item, the REST/API *customers* call is launched and *customers* list definition is used.<br>
After clicking the *employees* item, the REST/API *employee* call is launched and *employee* list definition is used.
