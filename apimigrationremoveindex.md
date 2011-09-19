# removeIndex()

## Usage
Add database index on a table column.

## Function Syntax
```coldfusion
removeIndex(table,indexName);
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
    <td>indexName</td>
    <td>string</td>
    <td>Yes</td>
    <td></td>
    <td>name of index to remove</td>
  </tr>
</table>

## Examples
```coldfusion
removeIndex(table='members',indexName='members_username');
```