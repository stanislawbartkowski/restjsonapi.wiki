# General

This form describes the table view layout

# Form structure

| Key        | Type           | Description  | Example
| ------------- |-------------| -----| ------ |
| list? |  string | REST/API to deliver data, maps to 'yaml' file in *restdir* directory, can contain path | |
| params? | Record<string, FieldValue>
| listdef? | string
| onRowClick? | (r: any) => void
| canDisplay? | FCanDisplay
| isCurrentDB? | FIsCurrentDB
| vars? | TRow 
| nopaging? | boolean
| restaction? | string
| method? | HTTPMETHOD 
| upload? | boolean
| component? | string

