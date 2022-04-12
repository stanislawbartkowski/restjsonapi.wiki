# General

This form describes the data to deliver the table 

# RestTableParam, form structure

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

