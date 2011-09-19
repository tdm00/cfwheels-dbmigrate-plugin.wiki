# date()

## Usage
Adds a date column definition to the table definition object

## Function Syntax
```coldfusion
t.date(columnNames[,default,null]);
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
      <td>columnNames</td>
      <td>string</td>
      <td>Yes</td>
      <td></td>
      <td>one or more column names, comma delimited</td>
    </tr>
    <tr>
      <td>default</td>
      <td>string | integer</td>
      <td>No</td>
      <td></td>
      <td>default value for column</td>
    </tr>
    <tr>
      <td>null</td>
      <td>boolean</td>
      <td>No</td>
      <td></td>
      <td>whether nulls are allowed</td>
    </tr>
</table>

## Notes
Some databases cannot store a date alone and will use a [datetime](apitabledefinitiondatetime) data type instead.

## Examples
