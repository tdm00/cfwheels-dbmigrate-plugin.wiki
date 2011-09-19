# create()

## Usage
Creates the table in the database, using the column definitions provided to the Table Definition object. If the force parameter was set when [creating the Table Definition](apimigrationcreatetable), then the table (if it already exists) will be dropped first.

## Function Syntax
```coldfusion
t = createTable(name);
// ... one or more column definitions here ...
t.create();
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
      <td colspan="5">None</td>
      <td>string</td>
      <td>Yes</td>
      <td></td>
      <td>one or more column names, comma delimited</td>
    </tr>
</table>
