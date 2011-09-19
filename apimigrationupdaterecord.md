# updateRecord()

## Usage
Updates a record in a table.

## Function Syntax
```coldfusion
updateRecord(table[,where][[,columnName=columnValue]]);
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
      <td>table</td>
      <td>string</td>
      <td>Yes</td>
      <td></td>
      <td>Name of table to update records</td>
    </tr>
    <tr>
      <td>where</td>
      <td>string</td>
      <td>No</td>
      <td></td>
      <td>Where condition</td>
    </tr>
    <tr>
      <td>one or more columnNames</td>
      <td>string</td>
      <td>No</td>
      <td></td>
      <td>Use column name as argument name and value</td>
    </tr>
</table>

## Examples
```coldfusion
updateRecord(table='members',where='id=1',status='Active');
```