The TranceSQL Postgres driver offers some additional support for Postgres-specific features.

## Event Listeners for NOTIFY/LISTEN

The [LISTEN](https://www.postgresql.org/docs/9/sql-listen.html) command is supported via the `PostgresDatabase` class's `CreateListenerAsync()` method. This method accepts a notification channel and returns an event listener which provides an observable property and an awaitable method for waiting on the open connection.

```csharp
var db = new PostgresDatabase(connectionString);

using (var listener = await db.CreateListenerAsync("events"))
{
    listener.Observable.Subscribe(v => Console.WriteLine($"Received '{v}'"));
    Console.WriteLine("Listening...");
    await listener.AwaitAsync();
}

// Somewhere else...

var db = new PostgresDatabase(connectionString);
var command = new Command(db)
{
    new Select { Columns = new Function("pg_notify", Constant.Unsafe("events"), new Value("Hello Events")) }
};

await command.ExecuteAsync();

```
