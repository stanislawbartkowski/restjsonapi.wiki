# General

This form describes the table view layout

# Form structure

| Key        | Type           | Description  | Example
| ------------- |-------------| -----| ------ |
| list? |  string | REST/API to deliver data, maps to 'yaml' file in *restdir* directory, can contain path | |
| params? | Record<string, FieldValue> | URL query parameters for *list* REST/API call | params: { id: 5} => maps to ?id=5
| listdef? | string | REST/API call to fetch 
| onRowClick? | (r: any) => void
| canDisplay? | FCanDisplay
| isCurrentDB? | FIsCurrentDB
| vars? | TRow 
| nopaging? | boolean
| restaction? | string
| method? | HTTPMETHOD 
| upload? | boolean
| component? | string

