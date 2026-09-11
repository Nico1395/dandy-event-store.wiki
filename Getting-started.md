# Packages
## Dependency Graph
There is a number of DandyEventStore-packages available. Not all of them are going to be needed in your project. To transparently communicate what packages exist, what they do, how they relate to each other and what packages are needed for your use case, you should consult the package diagram below:

![Package dependency graph](https://github.com/Nico1395/dandy-event-store/blob/main/package-dependency-graph.drawio.png)

## Choosing the right packages
When choosing the right packages for your project, you have to answer two questions:
1. What database system is being used for the event store?
2. What serializer is going to be used?

DandyEventStore supports any database system for which a driver exists. Since there is no technical reason to not use any generic, popular database system, a driver for one can easily be implemented if it doesn't exist yet but is still needed.

DandyEventStore has serialization support for both `System.Text.Json` and `Newtonsoft.Json`. That selection of serialization frameworks should cover the needs of most developers. Serializer options/configurations for both variants are configurable. If youre not sure what serializer to prefer, just pick `System.Text.Json`, it'll probably do.

As a results the following **three** packages are needed:
1. `DandyEventStore.Core`
2. `DandyEventStore.Persistence.{database-driver-of-choice}` (such as `DandyEventStore.Persistence.Sql.Npgsql`)
3. `DandyEventStore.Serialization.{serializer-of-choice}` (such as `DandyEventStore.Serialization.SystemTextJson`)

## Example setup
The following example setup uses `System.Text.Json` and a PostgreSQL database.

### Configuring services
Add the packages `DandyEventStore.Core`, `DandyEventStore.Persistence.Sql.Npgsql` and `DandyEventStore.Serialization.SystemTextJson` via NuGet to your project. Configure your application's `IServiceCollection`
```cs
services.AddDandyEventStore(cfg =>
{
    cfg.ScanInAssemblies(typeof(DefaultFixture).Assembly);
    cfg.UseSystemTextJson();
    cfg.UseSqlite(sqlite =>
    {
        sqlite.WithConnectionString("Data Source=Tests;Mode=Memory;Cache=Shared");
    });
});
```

### Configuring aggregates

### Configuring events

### Configuring event subscribers