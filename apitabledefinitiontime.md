# Table Definitions :: time function
## Usage
Adds a time column definition to the table definition object

```coldfusion
t.time(columnNames[,default,null]);
```
## Parameters
Parameter	Required	Default	Description
columnNames	Yes		one or more column names, camelCase recommended, comma delimited
default	No		default value for column
null	No		boolean, whether nulls are allowed

### Notes
Some databases cannot store a time alone and will use a datetime data type instead.