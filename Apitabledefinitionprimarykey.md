# primaryKey()

## Usage
Adds a primary key definition to the table. this method also allows for multiple primary keys

## Function Syntax
```coldfusion
t.primaryKey(name,[,type,autoIncrement,limit,precision,scale,references,onUpdate,onDelete]);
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
    <td>primary key column name</td>
  </tr>
  <tr>
    <td>type</td>
    <td>string</td>
    <td>No</td>
    <td>integer</td>
    <td>type of column, allowed types include primaryKey, [binary](apitabledefinitionbinary), [boolean](apitabledefinitionboolean), [date](apitabledefinitiondate), [datetime](apitabledefinitiondatetime), [decimal](apitabledefinitiondecimal), [float](apitabledefinitionfloat.md), [integer](apitabledefinitioninteger), [string](apitabledefinitionstring), [text](apitabledefinitiontext), [time](apitabledefinitiontime), [timestamp](apitabledefinitiontimestamp)</td>
  </tr>
  <tr>
    <td>autoIncrement</td>
    <td>boolean</td>
    <td>No</td>
    <td>false</td>
    <td></td>
  </tr>
  <tr>
    <td>limit</td>
    <td>integer</td>
    <td>No</td>
    <td></td>
    <td>character or integer size limit for column</td>
  </tr>
  <tr>
    <td>precision</td>
    <td>integer</td>
    <td>No</td>
    <td></td>
    <td>precision value for decimal columns, i.e. number of digits the column can hold</td>
  </tr>
  <tr>
    <td>scale</td>
    <td>integer</td>
    <td>No</td>
    <td></td>
    <td>scale value for decimal columns, i.e. number of digits that can be placed to the right of the decimal point (must be less than or equal to precision)</td>
  </tr>
  <tr>
    <td>references</td>
    <td>string</td>
    <td>No</td>
    <td></td>
    <td>table this primary key should reference as a foreign key</td>
  </tr>
  <tr>
    <td>onUpdate</td>
    <td>string</td>
    <td>No</td>
    <td></td>
    <td>how you want the constraint to act on update. possible values include `none`, `null`, or `cascade` which can also be set to `true`.</td>
  </tr>
  <tr>
    <td>onDelete</td>
    <td>string</td>
    <td>No</td>
    <td></td>
    <td>how you want the constraint to act on delete. possible values include `none`, `null`, or `cascade` which can also be set to `true`.</td>
  </tr>
</table>

## Notes


## Examples