# string()

## Usage
Adds a string column definition to the table definition object

## Function Syntax
```coldfusion
t.string(columnNames[,default,null,limit]);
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
      <td>columnNames</td>
      <td>string</td>
      <td>Yes</td>
      <td></td>
      <td>one or more column names, comma delimited</td>
    </tr>
    <tr>
      <td>default</td>
      <td>integer | float</td>
      <td>No</td>
      <td>NULL</td>
      <td>default value for column</td>
    </tr>
    <tr>
      <td>null</td>
      <td>boolean</td>
      <td>No</td>
      <td></td>
      <td>if nulls are allowed</td>
    </tr>
    <tr>
      <td>limit</td>
      <td>integer</td>
      <td>No</td>
      <td></td>
      <td>character size limit for column</td>
    </tr>
</table>

## Example
```coldfusion
t.string(columnNames="familyname",default="",null=true,limit="255");
```

## Notes
Please check your database documentation for maximum limits for string (VARCHAR) data types.
