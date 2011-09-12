# addRecord()

## Description
Generates SQL syntax to add a new record to an existing database table

## Function Syntax
addRecord(table[[,columnName=columnValue]]);

## Parameters


<table>
    <tr>
      <td>Parameter</td>
      <td>Type</td>
      <td>Required</td>
      <td>Default</td>
      <td>Description</td>
    </tr>
</table>



|| Parameter || Type || Required || Default || Description
| table | string | Yes | | Name of an existing table to add a new record to |
| columns | string | Yes | | List of columns and values to insert |

## Examples
    addRecord(table='members',id=1,username='admin',password='#Hash("admin")#');

