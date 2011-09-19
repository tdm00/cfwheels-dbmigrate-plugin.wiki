# removeRecord() function

## Usage
Removes one or more records from a table.

```coldfusion
removeRecord(table[,where]);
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
    <td>name of the table to remove records from</td>
  </tr>
  <tr>
    <td>where</td>
    <td>string</td>
    <td>no</td>
    <td></td>
    <td>where condition (see examples below)</td>
  </tr>
</table>


## Examples

### Removing a record using a primary key or integer value
```coldfusion
removeRecord(table='members',where='id=1');
removeRecord(table="sampletypes",where="name='Bone Core'");
```

### Removing a record using a string value
```coldfusion
removeRecord(table="members",where="lastname='smith' AND firstname='john'");
```