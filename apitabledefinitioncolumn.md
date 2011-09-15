# Table Definitions :: column function

## Usage
Adds a column definition to the table definition object

```coldfusion
t.column(columnName,columnType[,default,null,limit,precision,scale]);
```

## Parameters
Parameter	Required	Default	Description
columnName	Yes		name of column, camelCase recommended
columnType	Yes		type of column, allowed types include primaryKey, binary, boolean, date, datetime, decimal, float, integer, string, text, time, timestamp
default	No		default value for column
null	No		boolean, whether nulls are allowed
limit	No		number, character or integer size limit for column
precision	No		number, precision value for decimal columns, i.e. number of digits the column can hold
scale	No		number, scale value for decimal columns, i.e. number of digits that can be placed to the right of the decimal point (must be less than or equal to precision)

## Notes
You will probably rarely use this function directly, instead you will probably want to make use of the different alias functions for different data types (eg. string, text, integer etc.).