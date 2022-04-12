# General

It describes the 'yaml' data format to deliver and display tables

## RestTableParam

Describes the REST/API calls to deliver the data and the display description

| Key        | Type           | Default| Description  | Example
| ------------- |-------------| -----| --- | ------ |
| list? |  string | | REST/API to deliver data, maps to 'yaml' file in *restdir* directory, can contain path | |
| params? | (no params) | Record<string, FieldValue> | URL query parameters for *list* REST/API call | params: { id: 5} => maps to ?id=5
| listdef? | If not defined, *list* i sused | string | REST/API call to fetch table view description. Maps to 'yaml' file in *listdef* directory
| onRowClick? | (r: any) => void | | Internal
| canDisplay? | FCanDisplay | | Internal
| isCurrentDB? | FIsCurrentDB | | Internal
| vars? | TRow | | Internal
| nopaging? | boolean |  false | If *true*, the paging footer is not displayed 
| restaction? | string | | Internal
| method? | HTTPMETHOD | GET |  HTTP method for 'list' call. Possible values: GET/PUT/POST/DELETE.
| upload? | boolean | false | If *true*, the data is uploaded to the server side. Valid only for PUT/POST/DELETE
| component? | string | | Name of the custom component

## ColumnList

It describes the table view description

| Key        | Type           | Default| Description  | Example
| ------------- |-------------| -----| --- | ------ |
| rowkey? | number\|string | (no rowkey) | The 'key' parameter for table rendering
| header? | FormMessage | (no header) | The table header
| columns | TColumns[] | | The columns description
| cards?  | TColumn[] | | The data is displayed as 'Card'
| extendable? | TAction | (no expansion) | Table row expansion
| toolbar? | TableToolBar | (no toolbar) | Toolbar and additional actions like "Add new"
| summary? | TSummary | (no summary) | Footer with summary |

