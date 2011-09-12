# addRecord()

## Description
Generates SQL syntax to add a new record to an existing database table

## Function Syntax
addRecord(table[\[,columnName=columnValue]\]\);
addRecord\(table[[,columnName=columnValue]]);

addRecord(table\[[,columnName=columnValue]]\);

addRecord(table[[,columnName=columnValue]\]\);
addRecord(table[[,columnName=columnValue\]\]\);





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
      <td>Name of an existing table to add a new record to</td>
    </tr>
    <tr>
      <td>column(s)</td>
      <td>string</td>
      <td>Yes</td>
      <td></td>
      <td>List of cloumns and values to insert</td>
    </tr>
</table>

## Examples
    addRecord(table='members',id=1,username='admin',password='#Hash("admin")#');

