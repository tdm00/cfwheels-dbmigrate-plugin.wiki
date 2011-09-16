# Migration :: execute function

## Usage
Executes a raw sql query, generally used for database specific features.

```coldfusion
execute(sql);
```

## Parameters
Parameter	Required	Default	Description
sql	Yes		SQL Query statement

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