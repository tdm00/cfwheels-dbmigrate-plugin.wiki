# Migration :: removeRecord function

## Usage
Removes one or more records from a table.

```coldfusion
removeRecord(table[,where]);
```

## Parameters
Parameter	Required	Default	Description
table	Yes		Name of table to remove records from
where	No		Where condition

## Examples
```coldfusion
removeRecord(table='members',where='id=1');
```