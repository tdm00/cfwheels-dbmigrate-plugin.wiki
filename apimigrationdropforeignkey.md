# dropForeignKey()

## Usage
Drop a foreign key constraint from the database.

## Function Syntax
```coldfusion
dropForeignKey(table,keyName);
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
    <td>table name</td>
  </tr>
  <tr>
    <td>keyName</td>
    <td>boolean</td>
    <td>Yes</td>
    <td></td>
    <td>name of foreign key constraint</td>
  </tr>
</table>

## Examples
```coldfusion
dropForeignKey(table='members',keyName='FK_members_membertypes');
```