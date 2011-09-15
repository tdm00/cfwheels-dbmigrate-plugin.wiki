# renameTable()

## Description
Generates SQL syntax to rename an existing database table

## Function Syntax
renameTable(oldName,newName);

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
    <td>oldName</td>
    <td>string</td>
    <td>Yes</td>
    <td></td>
    <td>current table name</td>
  </tr>
  <tr>
    <td>newName</td>
    <td>string</td>
    <td>Yes</td>
    <td></td>
    <td>new table name</td>
  </tr>
</table>

## Examples
    renameTable(oldName='members',newName='users');

