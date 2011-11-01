# addRecord()

## Description
Generates SQL syntax to add a new record to an existing database table

## Function Syntax
```coldfusion
addRecord(table[[,columnName=columnValue\]\]\);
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
      <td>Name of an existing table to add a new record to</td>
    </tr>
    <tr>
      <td>column(s)</td>
      <td>string</td>
      <td>Yes</td>
      <td></td>
      <td>List of columns and values to insert</td>
    </tr>
</table>

## Examples
```coldfusion
addRecord(table='members',id=1,username='admin',password='#Hash("admin")#');
```

## Limits
There is a maximum number of addRecord statements that can be used in a single migration.  However, this limit is different depending on factors such as the application server hardware, database database server hardware, network connectivity between the two and timeout values that maybe set for all of these systems.
The maximum tested addRecord statements in one migration to date was 2486 on a slow local development system.
It's recommended to have no more then 2000 addRecord statements in a single migration file.