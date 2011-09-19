# removeColumn()

## Usage
Removes a column from a table.

## Function Syntax
```coldfusion
removeColumn(table[,columnName,referenceName]);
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
    <td>existing table name</td>
  </tr>
  <tr>
    <td>columnName</td>
    <td>string</td>
    <td>No</td>
    <td></td>
    <td>existing column name</td>
  </tr>
  <tr>
    <td>referenceName</td>
    <td>string</td>
    <td>No</td>
    <td></td>
    <td>name of reference that was used to create column</td>
  </tr>
</table>

Parameter	Required	Default	Description
table	Yes		existing table name
columnName	No		existing column name
referenceName	No		name of reference that was used to create column

## Examples
```coldfusion
removeColumn(table='members',columnName='status');

removeColumn(table='members',referenceName='membertype');
```