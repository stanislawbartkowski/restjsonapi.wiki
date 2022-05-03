# Summary

This feature describes the table header and details drawer for row description

Important: while calling JS function, different values are passed as *row* and *vars* arguments. For row description, the *row* parameter is the row values. In the table header for modal dialogs, the *vars* parameter contains the values from the calling row.

# TShowDetails

| Attribute | Format | Default | Description
| --- | ----- | ----- | ---- |
| title? | FormMessage | (no title) | The title in header section
| props? | PropsType | (no props) | Additional properties passed to the widget
| toolbar? | TableToolBar | (no toolbar) | Additional action s
| collist? | ColumnList | (no details section) | Details content
