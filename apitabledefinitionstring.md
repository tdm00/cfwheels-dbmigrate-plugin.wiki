# Table Definitions :: string function

## Usage
Adds a string column definition to the table definition object

```coldfusion
t.string(columnNames[,default,null,limit]);
```

## Parameters
Parameter	Required	Default	Description
columnNames	Yes		one or more column names, camelCase recommended, comma delimited
default	No		default value for column
null	No		boolean, whether nulls are allowed
limit	No		number, character size limit for column
### Notes
Please check your database documentation for maximum limits for string (VARCHAR) data types.

## Example
```coldfusion
t.string(columnNames="familyname",default="",null=true,limit="255");
```