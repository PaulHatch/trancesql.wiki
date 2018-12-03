A `Command` instance is an enumerable collection of `ISqlStatement` instances. A `Command` requires one or more statements representing SQL operations to be rendered and executed. Statements include CRUD operations, as well as operations like `IF`, `CREATE`, and transaction statements.

## Statement Conventions

Statements make particularly heavy use of two C# language features in order to support code which is easier to read and write: implicit casting and collection initialization. For example, the `Select` command defines a `Columns` property which uses a special collection type that both supports implicit casting from `System.String` and `TranceSql.Column` as well as provides a number of `Add` overloads to simplify defining columns for the command.

This means if we only want to select a single column, we can simply assign the columns property like so:

```csharp
new Select
{
  Columns = "column1"
}
// or
new Select
{
  Columns = new Column("column1")
}
// or
new Select
{
  Columns = { "column1" }
}
// or
new Select
{
  Columns = { new Column("column1") }
}
// All of these are equivalent 
```

Multiple collection initializers provided allow for various scenarios, for example to specify the table name for a column, we can use the `Add(string, string)` initializer.

```csharp
new Select
{
  Columns = { { "my_table" "column1" } }
}
```

Since collection initializers support "mix and match" types, we can use this to define a query clause with many elements of mixed types:

```csharp
new Select
{
  Columns = { 
    { "my_table" "column1" },
    "column2",
    new Parameter("P1").As("param")
  }
}
// This will render something like "SELECT my_table.column, column2, @P1 AS param..."
// depending on the database being used.
```

The goal of each of statement's API is to minimize the amount of extraneous code which appears in the query definition, making the result close to the actual SQL command text it represents in order to minimize the cognitive load required to translate between the two.

# Select

The `Select` statement includes the following properties:

### Columns
The columns property is a column collection which may be assigned or initialized with one or more SQL element values. Any ISqlElement is allowed, however obviously not all elements are valid.

| Method | Type | Result |
| ------ | ---- | ------ |
| implicit cast | `string` | Single `Column` with specified string as name | 
| implicit cast | `ExpressionElement` | Single column using provided element |
| implicit cast | `Alias` | Single aliased element | 
| list initializer | `Add(ISqlElement column)` | Element provided |
| list initializer | `Add(string column)` | `Column` with specified name |
| list initializer | `Add(string table, string string)` | `Column` with specified column and table names |
| list initializer | `Add(string schema, string table, string string)` | `Column` with specified column, table, and schema name |



# Insert
TODO

# Update
TODO

# Delete
TODO