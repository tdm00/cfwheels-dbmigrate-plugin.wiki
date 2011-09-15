# Table Definitions :: create function

## Usage
Creates the table in the database, using the column definitions provided to the Table Definition object. If the force parameter was set when [creating the Table Definition](apimigrationcreatetable), then the table (if it already exists) will be dropped first.

```coldfusion
t = createTable(name);
// ... one or more column definitions here ...
t.create();
```

## Parameters

### None