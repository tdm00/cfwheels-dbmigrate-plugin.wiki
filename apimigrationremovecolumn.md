# Migration :: removeColumn function

## Usage
Removes a column from a table.

```coldfusion
removeColumn(table[,columnName,referenceName]);
```

## Parameters
Parameter	Required	Default	Description
table	Yes		existing table name
columnName	No		existing column name
referenceName	No		name of reference that was used to create column

## Examples
```coldfusion
removeColumn(table='members',columnName='status');
removeColumn(table='members',referenceName='membertype');
```