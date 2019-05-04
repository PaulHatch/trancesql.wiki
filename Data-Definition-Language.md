As of version 0.8.0, all data definition language elements have been moved into the `TranceSql.Ddl` package. This package is designated as a prerelease version. As of this writing, there are no plans to extend DDL support beyond what is used by integration tests. The database schema is generally defined outside the context of an application or service's runtime code, and offering comprehensive support for each SQL variant is too large of an undertaking to prioritize at this time.

## Supported Statements

Currently `TranceSql.Ddl` offers the following SQL statements:

- CreateSchema
- CreateTable
- CreateIndex

These provide the basic generic statements. In addition, the `CreateTable` class offers a static generic method `From<T>` which can generate a table based on a type, taking a best effort attempt to map the public properties of the class to their appropriate type for the dialect of SQL being used.