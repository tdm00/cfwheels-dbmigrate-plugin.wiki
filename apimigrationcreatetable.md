# createTable()

## Usage
Creates a table definition object

## Function Syntax
```coldfusion
t = createTable(name[,force,id,primaryKey]);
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
    <td>table name, in pluralized form</td>
  </tr>
  <tr>
    <td>force</td>
    <td>boolean</td>
    <td>No</td>
    <td>False</td>
    <td> whether or not to drop table of same name before creating new one</td>
  </tr>
  <tr>
    <td>id</td>
    <td>boolean</td>
    <td>No</td>
    <td>True</td>
    <td>if false, defines a table with no primary key</td>
  </tr>
  <tr>
    <td>primaryKey</td>
    <td>string</td>
    <td>No</td>
    <td>id</td>
    <td>overrides default primary key name</td>
  </tr>
</table>


## Notes
Note that the table will not be created in the database until you call the [create](apitabledefinitioncreate) function on the table definition object.

## Examples
```coldfusion
// basic create table
t = createTable('members');

// force table to be dropped, if exists, before creating
t = createTable(name='members',force=true);

// create table with no primary key
// (e.g. can be used for hasMany relationship joining tables)
t = createTable(name='membermailinglists',id=false);

// create a table with a different primary key name
t = createTable(name='members',primaryKey='memberId');
```
