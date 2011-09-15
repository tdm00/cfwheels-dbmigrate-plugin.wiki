# Table Definitions :: text function

## Usage
Adds a text column definition to the table definition object

```coldfusion
t.text(columnNames[,default,null]);
```
## Parameters
Parameter	Required	Default	Description
columnNames	Yes		one or more column names, camelCase recommended, comma delimited
default	No		default value for column
null	No		boolean, whether nulls are allowed
### Notes
Some databases may not allow a default value to be set for columns with text data type.