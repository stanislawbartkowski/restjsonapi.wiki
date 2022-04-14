## General

This page describes the format to display a single column in the table

## Column/Field type

| Field name | Description
| --- | ---- |
| number | JSon number |
| string | JSon string |
| date | JSon string as a date, format: YYYY-MM-DD
| boolean | JSon boolean, true/false
| money | JSon number always displayed having two digits after decimal point


## TColumn description

| Key        | Type           | Default| Description  | Example
| ------------- |-------------| -----| --- | ------ |
| field | string | mandatory |  Column identifier in the source data 
| fieldtype? | FIELDTYPE | string | 
| coltitle? | string |  field |The column title as localized string. If not provided, *field* is used as localized string
| addstyle? | AddStyle
| props? | PropsType
| showdetails? | ShowDetails \| boolean
| ident? | string |
| value? | ColumnValue
| tags? | TTags
| actions? | TActions
| nofilter? | boolean
| nosort? | boolean
| badge?: | TBadge
| sum? | boolean  

## fieldtype 
