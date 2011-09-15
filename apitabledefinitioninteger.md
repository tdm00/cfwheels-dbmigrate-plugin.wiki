# Table Definitions :: integer function
## Usage
Adds a integer column definition to the table definition object

```coldfusion
t.integer(columnNames[,default,null,limit]);
```

##Parameters
Parameter	Required	Default	Description
columnNames	Yes		one or more column names, camelCase recommended, comma delimited
default	No		default value for column
null	No		boolean, whether nulls are allowed
limit	No		number, integer size limit for column

### Notes
Please check your database documentation for maximum limits for integer data types.