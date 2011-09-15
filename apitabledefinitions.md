# Table Definitions

Once you have a TableDefinition object, returned from calling [createTable](createtable) or [changeTable](changetable) in migration script, e.g.

```coldfusion
t = createTable('users');
```

you can use these functions to add columns to your table:

* [column](apitabledefinitioncolumn)
* [binary](apitabledefinitionbinary)
* [boolean](apitabledefinitionboolean)
* [date](apitabledefinitiondate)
* [datetime](apitabledefinitiondatetime)
* [decimal](apitabledefinitiondecimal)
* [float](apitabledefinitionfloat)
* [integer](apitabledefinitioninteger)
* [string](apitabledefinitionstring)
* [text](apitabledefinitiontext)
* [time](apitabledefinitiontime)
* [timestamp](apitabledefinitiontimestamp)
* [timestamps](apitabledefinitiontimestamps)
* [references](apitabledefinitionreferences)
then use these functions to commit the changes to the database:

* [create](apitabledefinitioncreate)
* [change](apitabledefinitionchange)