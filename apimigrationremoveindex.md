# Migration :: removeIndex function

## Usage
Add database index on a table column.

```coldfusion
removeIndex(table,indexName);
```

## Parameters
Parameter	Required	Default	Description
table	Yes		table name
indexName	Yes		name of index to remove

## Examples
```coldfusion
removeIndex(table='members',indexName='members_username');
```