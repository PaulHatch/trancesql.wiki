Once a query command is ready to be run, the results of the query can be obtained by calling one of the fetch methods. Execution
methods come in four flavors, _synchronous_, _asynchronous_, _cached_ and _deferred_.

## Results Mapping Type

Each flavor of execution provides several mapping options for obtaining query results. The goal of these options is to provide
results in a convenient way, minimizing the amount of code required for transformation to keep data access code clean and easy
to read.

### Conventions-based Mapping

TraceSQL provides conversions based mapping to data types using simple rules, result columns are matched to constructor parameters
or settable property names.

### Multiple Results

There are several options for handling queries which return multiple results. If the results are relate to the same root entity,
for example you are fetching a single `customer` record with a one-to-many set of `orders`, you can simply provide the properties
these are to be mapped to. The first result set will be mapped to the customer, the second result set will automatically be mapped
and assigned to the resulting `Customer.Orders` property.

### Dictionary Mapping

TranceSQL provides two types of mapping results to dictionaries, one for results with two columns, and one for single row
results where each column is mapped to a key.

For a row-keyed dictionary, the first column selected is used as a the dictionary key, the second as the value. This means you
generally want to select a column which is either the primary key or a unique value, or in some other way constrain the query to
ensure that the first column is unique, otherwise an exception will be thrown.

A column-keyed dictionary supports any number of columns (again, column names must be unique), but only maps a single row. This
method can be useful for dynamically generated queries as it does not require a predefined schema.
