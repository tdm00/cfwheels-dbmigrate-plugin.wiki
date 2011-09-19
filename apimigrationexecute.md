# execute()

## Usage
Executes a raw sql query, generally used for database specific features.

## Function Syntax
```coldfusion
execute(sql);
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
    <td>sql</td>
    <td>string</td>
    <td>Yes</td>
    <td></td>
    <td>SQL statement to execute</td>
  </tr>
</table>

## Example
```coldfusion
<cfcomponent extends="plugins.dbmigrate.Migration" hint="add composite primary key to tagging table">
  <cffunction name="up">
    <cfscript>
      execute('ALTER TABLE mydb.taggings ADD PRIMARY KEY (tagid,callid);');
    </cfscript>
  </cffunction>
  <cffunction name="down">
    <cfscript>
      execute('ALTER TABLE mydb.taggings DROP PRIMARY KEY');
    </cfscript>
  </cffunction>
</cfcomponent>
```