# Migration :: dropForeignKey function

## Usage
Drop a foreign key constraint from the database.

```coldfusion
dropForeignKey(table,keyName);
```

## Parameters
Parameter	Required	Default	Description
table	Yes		table name
keyName	Yes		name of foreign key contraint

## Examples
```coldfusion
dropForeignKey(table='members',keyName='FK_members_membertypes');
```