# Migration :: dropReference function

## Usage
Drop a foreign key constraint from the database, using the reference name that was used to create it.

```coldfusion
dropReference(table,referenceName);
```

## Parameters
Parameter	Required	Default	Description
table	Yes		existing table name
referenceName	Yes		name of reference that was used to create the foreign key contraint

## Examples
```coldfusion
dropReference(table='members',referenceName='membertype');
// note this is really just an alias for
dropForeignKey(table='members',keyName='FK_members_membertypes');
```