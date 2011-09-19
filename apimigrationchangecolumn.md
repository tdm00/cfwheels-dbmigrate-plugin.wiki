# changeColumn()

## Description
Change a column definition for an existing column in a table.

## Function Syntax
```coldfusion
changeColumn(table,columnName,columnType[,referenceName,default,null,limit,precision,scale,addColumns]);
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
      <td>Existing table name found in the database</td>
    </tr>
    <tr>
      <td>columnName</td>
      <td>string</td>
      <td>Yes</td>
      <td></td>
      <td>Existing column name to change</td>
    </tr>
    <tr>
      <td>columnType</td>
      <td>string</td>
      <td>Yes</td>
      <td></td>
      <td>New type for the column</td>
    </tr>
    <tr>
      <td>referenceName</td>
      <td>string</td>
      <td>No</td>
      <td></td>
      <td>Name for new reference column, required if columnType is 'reference'</td>
    </tr>
    <tr>
      <td>default</td>
      <td>string</td>
      <td>No</td>
      <td></td>
      <td>Default value for column</td>
    </tr>
    <tr>
      <td>null</td>
      <td>boolean</td>
      <td>No</td>
      <td></td>
      <td>Specifies if nulls are allowed in this column</td>
    </tr>
    <tr>
      <td>limit</td>
      <td>integer</td>
      <td>No</td>
      <td></td>
      <td>Character limit or integer size for column</td>
    </tr>
    <tr>
      <td>precision</td>
      <td>integer</td>
      <td>No</td>
      <td></td>
      <td>Used for decimal columns to specify the number of digits the column can hold</td>
    </tr>
    <tr>
      <td>scale</td>
      <td>integer</td>
      <td>No</td>
      <td></td>
      <td>number of digits that can be placed to the right of the decimal point</td>
    </tr>
    <tr>
      <td>addColumns</td>
      <td>boolean</td>
      <td>No</td>
      <td>False</td>
      <td>If set to true, attempts to add columns and database will likely throw an error if column already exists</td>
    </tr>
</table>

## Examples
```coldfusion
changeColumn(table='members',columnType='string',columnName='status',limit=50);
```

