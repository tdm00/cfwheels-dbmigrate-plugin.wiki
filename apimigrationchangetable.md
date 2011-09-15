# Migration :: changeTable function

## Usage
Creates a table definition object to apply multiple column definition changes to an existing table.

```coldfusion
t = changeTable(name);
```

## Parameters
Parameter	Required	Default	Description
name	Yes		existing table name

### Notes
Note that the table will not be modified in the database until you call the change function on the table definition object.

If a particular column name already exists in the table, the column definition will be changed, otherwise the column will be added.

If you only want to add or change a single column in the table, then it may be simpler to use either addColumn, changeColumn or renameColumn functions.

## Examples
```coldfusion
t = changeTable('members');
// ... add some column definition changes ...
t.change();
```