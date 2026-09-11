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

# Example setup
The following example setup uses `System.Text.Json` and a PostgreSQL database. A different choice of technology will be configured just like it.

## Configuring services
Add the packages `DandyEventStore.Core`, `DandyEventStore.Persistence.Sql.Npgsql` and `DandyEventStore.Serialization.SystemTextJson` via NuGet to your project. Configure your application's `IServiceCollection` using the `AddDandyEventStore` extension. The builder pattern of that extension allows adding any database driver and serializer implementation to your event store.

```cs
services.AddDandyEventStore(cfg =>
{
    cfg.ScanInAssemblies(typeof(DefaultFixture).Assembly);
    cfg.UseSystemTextJson();
    cfg.UseNpgqsl(npgsql =>
    {
        npgsql.WithConnectionString(connectionString);
    });
});
```

## Configuring aggregates
Aggregates do not need specific fields. Other frameworks sometimes require properties such as `Version` or an `Id` with specific access modifiers. Something like that is not needed with DandyEventStore, since one of its core philosophies is to allow keeping the domain of an application clean and not require developers to tie that domain to a framework.

Every apsect of an aggregate can be configured with the builder pattern of the `AddDandyEventStore` extension from [above](https://github.com/Nico1395/dandy-event-store/wiki/Getting-started#configuring-services). As an alternative attributes such as the `AggregateAttribute` and `AggregateFactoryAttribute` can be used to fully configure an aggregate as well.

However for replaying events and constructing an aggregate during replay, an aggregate needs to have some kind of factory. There are three ways of configuring an aggregate factory:
- Implement an `IAggregateFactory<TAggregate>`
- Configure a constructor `public Aggregate(Aggregate? snapshot, Envelope[] envelopes) { ... }`
  - Parameter names are _not_ important
  - Parameter ordering _is_ important)
- Static factory method `public static Aggregate Create(Aggregate? snapshot, Envelope[] envelopes) { ... }`
  - Method name is _not_ important
  - Parameter names are _not_ important
  - Parameter ordering _is_ important)

## Configuring events

## Configuring event subscribers