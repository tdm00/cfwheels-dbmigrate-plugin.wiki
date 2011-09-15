# Table Definitions :: references function

## Usage
Adds column definition to the table definition object for an association column (belongsTo, hasOne, hasMany) using the CFWheels conventions. Optionally adds a foreign key constraint.

```coldfusion
t.references(referenceNames[,default,null,polymorphic,foreignKey]);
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
      <td>referenceNames</td>
      <td>string</td>
      <td>Yes</td>
      <td></td>
      <td>one or more reference names (singular of referenced tables, eg. user), comma delimited</td>
    </tr>
    <tr>
      <td>default</td>
      <td>string</td>
      <td>No</td>
      <td>NULL</td>
      <td>default value for column</td>
    </tr>
    <tr>
      <td>null</td>
      <td>boolean</td>
      <td>No</td>
      <td>True</td>
      <td>whether nulls are allowed</td>
    </tr>
    <tr>
      <td>polymorphic</td>
      <td>boolean</td>
      <td>No</td>
      <td>False</td>
      <td>whether or not to create an Id/Type pair of columns for a polymorphic relationship</td>
    </tr>
    <tr>
      <td>foreignKey</td>
      <td>boolean</td>
      <td>No</td>
      <td>False</td>
      <td>whether or not to create a foreign key constraint, ignored if polymorphic set to True</td>
    </tr>
</table>

## Examples
```coldfusion
t.references('user');
```
will create a column called userid and a foreign key constraint to the id field in the users table.

```coldfusion
t.references(referenceNames='user',foreignKey=false);
```
will create a column called userid without creating a foreign key constraint.

```coldfusion
t.references(referenceNames='contact',polymorphic=true);
```
will create a columns for a polymorphic relationship called contactid and contacttype. You could make use of this in CFWheels by making the contacttype refer to a model name, then using model(this.contacttype).findByKey(this.contactid).

### Notes
Prior to version 0.4, the convention used for column names was camelCase (e.g. contentId and contentType)