# addIndex()

## Usage

Add database index on a table column.

## Function Syntax

```function
addIndex(table,columnNames[,unique,indexName]);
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
    <td>name of the table to add the index</td>
  </tr>
  <tr>
    <td>columnNames</td>
    <td>string</td>
    <td>Yes</td>
    <td></td>
    <td>one or more column names to index, comma separated</td>
  </tr>
  <tr>
    <td>unique</td>
    <td>boolean</td>
    <td>No</td>
    <td>false</td>
    <td>if true will create a unique index constraint</td>
  </tr>
  <tr>
    <td>indexName</td>
    <td>string</td>
    <td>No</td>
    <td>table name + underscore + first column name</td>
    <td>name to use for index</td>
  </tr>
</table>

## Examples
```function
addIndex(table='members',columnNames='username',unique=true);
```