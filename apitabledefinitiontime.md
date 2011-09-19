# time()

## Usage
Adds a time column definition to the table definition object

## Function Syntax
```coldfusion
t.time(columnNames[,default,null]);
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
      <td>integer | float</td>
      <td>No</td>
      <td>NULL</td>
      <td>default value for column</td>
    </tr>
    <tr>
      <td>null</td>
      <td>boolean</td>
      <td>No</td>
      <td></td>
      <td>if nulls are allowed</td>
    </tr>
</table>

## Examples

## Notes
Some databases cannot store a time alone and will use a datetime data type instead.