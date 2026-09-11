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

For the configuration of aggregates, events and subscribers, both the configuration API of the extension above or the respective attribute (`AggregateAttribute`, `EventAttribute` or `SubscriberAttribute`) can be used. If an event is configured using the configuration API but also adorned with attributes, the attributes will overwrite the entire previous configuration.

> [!NOTE]
> When relying on attributes to configure aggregates, events or subscribers assemblies have to be provided using `ScanInAssemblies` so the framework knows where to look. Attributes will be scanned and evaluated during startup and won't slow down the event store's operations.

## Keys
Aggregates, events and subscribers all have keys associated with them for the following reasons:
- Aggregates: Key is stored with every snapshot and used for its deserialization during aggregate replays.
- Events: Key is stored with every event and used for its deserialization when querying events.
- Subscribers: Key is stored (with every outbox-consumer entry) when the subscriber either succeeds or fails consuming an event and later used to filter out subscribers that have successfully consumed a given event.

> [!Note]
> All keys default to `Type.Name` of the given aggregate/event/subscriber type, unless configured otherwise.

> [!NOTE]
> If a type is not configured via the configuration API or attributes, it can be configured during the runtime when replaying it. This will default the key to `Type.Name` as expected.

The key has to be unique across the event store (for the given category: aggregate/event/subscriber). Multiple scenarios can occurr:
- If there are multiple types with the same name in different namespaces, they keys should be manually set to avoid a conflicts and errors.
- If a type is moved into a different namespace and not renamed, the key should not change. 
- If a type is renamed its key will change and thus should be manually configured.
Use the configuration API or the respective attribute (`AggregateAttribute`, `EventAttribute`, `SubscriberAttribute`) to configure the key if needed.

## Configuring aggregates
> [!IMPORTANT]
> Aggregates do *not* need specific fields. Other frameworks sometimes require properties such as `Version` or an `Id`. Something like that is not needed with DandyEventStore, since one of its core philosophies is to allow keeping the domain of an application clean and not require developers to tie that domain to a framework.

> [!IMPORTANT]
> Because aggregates are serialized and deserialized managing the accessors appropriately is mandatory. Thus properties that are to be persisted have to have a public `set` or `init` accessor. You can use serialization attributes of your chosen serializer to configure the exact behavior further.

### Aggregate factories
For replaying events and constructing an aggregate during replay, an aggregate needs to have some kind of factory. There are three ways of configuring an aggregate factory:
- Implement an `IAggregateFactory<TAggregate>`
- Configure a constructor `public Aggregate(Aggregate? snapshot, Envelope[] envelopes) { ... }`
  - Parameter names are _not_ important
  - Parameter ordering _is_ important)
- Static factory method `public static Aggregate Create(Aggregate? snapshot, Envelope[] envelopes) { ... }`
  - Method name is _not_ important
  - Parameter names are _not_ important
  - Parameter ordering _is_ important)

The `IAggregateFactory<TAggregate>` allows to implement a factory completely outside of the domain if that is necessary. The approaches including the static factory method and constructor, closely align with the many barebones and basic example implementations of event sourcing you can find on the 
internet. Both approaches allow implementing the specifics of how an aggregate processes events.

> [!NOTE]
> If an aggregate is not configured via the configuration API or attributes, it can be configured during the runtime when replaying it. The event store will attempt to resolve a factory. First a static factory method then a constructor with appropriate parameters, will be reflected. If neither exist, an implementation of `IAggreateFactory<TAggregate>` will be attempted to be resolved. If such a factory also doesn't exist, the replay will fail and intentionally throw an exception.

### Snapshots
Setting an aggregate's snapshot-interval in the configuration API or the `AggregateAttribute` activates snapshotting. A snapshot will always be created if snapshotting is enabled and `streamVersionBeforeAppendingEvents - streamVersionAfterAppendingEvents >= snapshotInterval` (see [this](https://github.com/Nico1395/dandy-event-store/blob/main/src/DandyEventStore/Configuration/Aggregates/AggregateConfiguration.cs)).

## Configuring events
Every apsect of an event can be configured with the configuration API of the `AddDandyEventStore` extension from [above](https://github.com/Nico1395/dandy-event-store/wiki/Getting-started#configuring-services). As an alternative the `EventAttribute` can be used to fully configure an event as well.

### Lifetime
An event's lifetime determines how long it's stored in the outbox of the event store. This does not affect how long it's stored in the event store itself. If an event expires it wont be consumable for any consumer anymore, regardless whether consumption succeeded or failed. An event will removed from the outbox after its expiration.

## Configuring event subscribers
Subscribers are implementations of `ISubscriber<TEvent>`. They will be automatically registered when specifying assemblies to `ScanInAssemblies`.

Subscribers have to be configured to be notified. When resolving what subscribers to notify after appending events, the target subscriber's configurations will be fetched to resolve and instantiate only the subscribers that are actually needed. The framework explicitly doesn't resolve all `ISubsciber<TEvent>` for a given `TEvent`, since the mode affects how the subscriber will be processed (more on that below). This is done to reduce the overhead of resolving concrete subscriber implementations and their dependencies.

### Mode
A subscriber's mode determines when a subscriber is notified. It can be set using the configuration API and the `SubscriberAttribute`.

When appending events to an event stream, right after events, outbox entries and the snapshot are stored in one transaction, subscribers configured with `SubscriberMode.Inline` are notified. Each subscriber generates a consumer entry for the outbox that is associated with the event's outbox entry. If the subscriber throws an exception, it will be stored as a failure and notified again asynchronously from that point on until the event expires or consumption succeeds. If the subscriber succeeds consuming the event it will be stored as a success and never notified of that event instance again.

Subscribers configured with `SubscriberMode.Async` are only notified asynchronously. If the subscriber throws an exception, it will be stored as a failure and notified again until the event expires or consumption succeeds. If the subscriber succeeds consuming the event it will be stored as a success and never notified of that event instance again.

### Exception handler
If needed exception handlers implementing `ISubscriberExceptionHandler<TEvent>` can be added. They will be automatically registered when specifying assemblies to `ScanInAssemblies`.