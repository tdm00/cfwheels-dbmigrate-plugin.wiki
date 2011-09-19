# timestamps()

## Usage
Adds 3 timestamp column definitions (createdat, updatedat, deletedat) to the table definition object following the CFWheels conventions for automated timestamps and soft deletes.

## Function Syntax
```coldfusion
t.timestamps();
```

## Parameters
None

## Notes
Prior to version 0.4, columns were camelCase (i.e. createdAt, updatedAt, deletedAt)