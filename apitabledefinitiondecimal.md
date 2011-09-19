# decimal()

## Usage
Adds a decimal column definition to the table definition object

## Function Syntax
```coldfusion
t.decimal(columnNames[,default,null,precision,scale]);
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
      <td></td>
      <td>default value for column</td>
    </tr>
    <tr>
      <td>null</td>
      <td>boolean</td>
      <td>No</td>
      <td></td>
      <td>whether nulls are allowed</td>
    </tr>
    <tr>
      <td>precision</td>
      <td>number</td>
      <td>No</td>
      <td></td>
      <td>precision value for decimal columns, i.e. number of digits the column can hold</td>
    </tr>
    <tr>
      <td>scale</td>
      <td>integer</td>
      <td>No</td>
      <td></td>
      <td>scale value for decimal columns, i.e. number of digits that can be placed to the right of the decimal point (must be less than or email to precision)</td>
    </tr>
</table>

## Examples