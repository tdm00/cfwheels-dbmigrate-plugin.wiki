# dropReference()

## Usage
Drop a foreign key constraint from the database, using the reference name that was used to create it.

## Function Syntax
```coldfusion
dropReference(table,referenceName);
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
      <td>Name of an existing table</td>
    </tr>
    <tr>
      <td>referenceName</td>
      <td>string</td>
      <td>Yes</td>
      <td></td>
      <td>name of reference that was used to create the foreign key constraint</td>
    </tr>
</table>

## Examples
```coldfusion
dropReference(table='members',referenceName='membertype');
// note this is really just an alias for
dropForeignKey(table='members',keyName='FK_members_membertypes');
```