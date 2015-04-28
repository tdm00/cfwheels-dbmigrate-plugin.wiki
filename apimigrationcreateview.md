# createTable()

## Usage
Creates a view definition object

## Function Syntax
```coldfusion
t = createView(name,);
```

## Parameters
<table>
  <tr>
    <td>Parameters</td>
  </tr>
  <tr>
    <td>name</td>
    <td>string</td>
    <td>yes</td>
    <td>&nbsp;</td>
    <td>The name of the view you wish to create</td>
  </tr>
  <tr>
    <td>force</td>
    <td>boolean</td>
    <td>No</td>
    <td>False</td>
    <td> whether or not to drop table of same name before creating new one</td>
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
