# column()

## Usage
Adds a column definition to the table definition object

## Function Syntax
```coldfusion
t.column(columnName,columnType[,default,null,limit,precision,scale]);
```

## Parameters
<table>
  <tr>
    <td>Parameter</td>
    <td>Type</td>
    <td>Required</td>
    <td>Default</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>columnName</td>
    <td>string</td>
    <td>Yes</td>
    <td></td>
    <td>name of column</td>
  </tr>
  <tr>
    <td>columnType</td>
    <td>string</td>
    <td>Yes</td>
    <td></td>
    <td>type of column, allowed types include primaryKey, [binary](apitabledefinitionbinary), [boolean](apitabledefinitionboolean), [date](apitabledefinitiondate), [datetime](apitabledefinitiondatetime), [decimal](apitabledefinitiondecimal), [float](apitabledefinitionfloat.md), [integer](apitabledefinitioninteger), [string](apitabledefinitionstring), [text](apitabledefinitiontext), [time](apitabledefinitiontime), [timestamp](apitabledefinitiontimestamp)</td>
  </tr>
  <tr>
    <td>default</td>
    <td>string|integer</td>
    <td>No</td>
    <td></td>
    <td>default value for the column, either a string or integer depending on the data type</td>
  </tr>
  <tr>
    <td>null</td>
    <td>boolean</td>
    <td>No</td>
    <td></td>
    <td>whether nulls are allowed</td>
  </tr>
  <tr>
    <td>limit</td>
    <td>integer</td>
    <td>No</td>
    <td></td>
    <td>character or integer size limit for column</td>
  </tr>
  <tr>
    <td>precision</td>
    <td>integer</td>
    <td>No</td>
    <td></td>
    <td>precision value for decimal columns, i.e. number of digits the column can hold</td>
  </tr>
  <tr>
    <td>scale</td>
    <td>integer</td>
    <td>No</td>
    <td></td>
    <td>scale value for decimal columns, i.e. number of digits that can be placed to the right of the decimal point (must be less than or equal to precision)</td>
  </tr>
</table>

## Notes
You will probably rarely use this function directly, instead you will probably want to make use of the different alias functions for different data types (eg. string, text, integer etc.).

## Examples
