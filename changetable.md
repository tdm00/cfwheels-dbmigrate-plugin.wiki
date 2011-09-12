# changeTable()

## Description
Generates SQL syntax to change multiple columns within an existing database table.  This can wrap multiple actions, such as createColumn, changeColumn, renameColumn or removeColumn.

## Function Syntax
changeTable(name);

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
      <td>name</td>
      <td>string</td>
      <td>Yes</td>
      <td></td>
      <td>Existing database table name to apply changes to</td>
    </tr>
</table>
## Examples
    t = changeTable('users');
    t.changeColumn(table='users',columnType='string',columnName='status',limit=50);
    t.change();

