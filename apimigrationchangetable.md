# changeTable()

## Usage
Creates a table definition object to apply multiple column definition changes to an existing table.

## Function Syntax
```coldfusion
t = changeTable(name);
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
    <td>name</td>
    <td>string</td>
    <td>Yes</td>
    <td></td>
    <td>existing table name</td>
  </tr>
</table>

## Notes
Note that the table will not be modified in the database until you call the [change](apitabledefinitionchange) function on the table definition object.

If a particular column name already exists in the table, the column definition will be changed, otherwise the column will be added.

If you only want to add or change a single column in the table, then it may be simpler to use either [addColumn](apimigrationaddcolumn), [changeColumn](apimigrationchangecolumn) or [renameColumn](apimigrationrenamecolumn) functions.

## Examples
```coldfusion
t = changeTable('members');
// ... add some column definition changes ...
t.change();
```