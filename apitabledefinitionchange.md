# change()

## Usage
Changes columns in the database based on the column definitions stored in this TableDefinition object created by the changeTable.

## Function Syntax
```coldfusion
t = changeTable(name);

// ... one or more column definitions here ...
t.change([addColumns]);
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
      <td>addColumns</td>
      <td>boolean</td>
      <td>No</td>
      <td>False</td>
      <td>if true, it will attempt to add new columns otherwise will check whether column exists to determine whether to add or update</td>
    </tr>
</table>

## Notes
If addColumns is set to true and the column already exists, your database will probably throw an error.

## Examples
