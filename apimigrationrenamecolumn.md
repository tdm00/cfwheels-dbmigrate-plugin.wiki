# renameColumn()

## Usage

Renames an existing column in a table

## Function Syntax

```coldfusion
renameColumn(table,columnName,newColumnName);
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
    <td>Yes</td>
    <td></td>
    <td>existing column name</td>
  </tr>
  <tr>
    <td>newColumnName</td>
    <td>string</td>
    <td>Yes</td>
    <td></td>
    <td>new name for column</td>
  </tr>
</table>

## Examples

```coldfusion
renameColumn(table='members',columnName='status',newColumnName='memberStatus');
```