# addColumn()

## Description

Adds a column to an existing table.

## Function Syntax

```coldfusion
addColumn(table,columnType[,columnName,referenceName,default,null,limit,precision,scale]);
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
    <td>existing table name</td>
  </tr>
  <tr>
    <td>columnType</td>
    <td>string</td>
    <td>Yes</td>
    <td></td>
    <td>type of column to add (based on list of [data types](datatypes))</td>
  </tr>
  <tr>
    <td>columnName</td>
    <td>string</td>
    <td>No</td>
    <td></td>
    <td>name for new column, required if columnType is not 'reference'</td>
  </tr>
  <tr>
    <td>referenceName</td>
    <td>string</td>
    <td>No</td>
    <td></td>
    <td>name for new reference column, see documentation for [references](apitabledefinitionreferences) function, required if columnType is 'reference'</td>
  </tr>
  <tr>
    <td>default</td>
    <td>string|integer</td>
    <td>No</td>
    <td></td>
    <td>default value for the column, either a string or integer depending on the data type</td>
  </tr>
  <tr>
    <td>null</td>
    <td>boolean</td>
    <td>No</td>
    <td></td>
    <td>whether nulls are allowed</td>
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
</table>

## Examples

```coldfusion
addColumn(table='members',columnType='string',columnName='status',limit=25);

addColumn(table='members',columnType='reference',referenceName='membertype');
```
