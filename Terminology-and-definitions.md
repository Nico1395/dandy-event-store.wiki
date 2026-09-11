This page details what terms are used in DandyEventStore and how they are defined. Don't fret, these aren't all too special and intersect with what you probably already know about event sourcing. But in case you don't or you have questions, then this page is for you.

# Terminology
## Aggregate
DandyEventStore does not have a different view of aggregates as domain-driven desing DDD. Just like in DDD an aggregate is a hierarchical data structure of entities with a root. An aggregate represents both a unitified whole and a transactional boundary. When a snapshot of an aggregate is taken, the entire aggregate is stored. When events are stored a stream ID has to be specified. This stream ID is the identifier of the aggregate's root.

## Aggregate factory
An aggregate factory is the method of choice that creates an aggregate from a snapshot and events. This can either be an implementation of `IAggregateFactory<TAggregate>` or a configured `Func<TAggregate?, Envelope[]>`.

## Event
An event represents data of some kind of real-life or digital occurance that has been observed, caught and possibly digitalized. Somehow that event data travelled from where it was first caught to the event stream in the event store.

## Envelope
Imagine you're writing a letter to your friend, then that letter contains data. You're stuffing that letter into an envelope. That envelope contains relevant metadata such as the addresses of recipient and sender. An envelope in the event store works in a similar way. We are not sending event data around, that's the concern of event-driven architecture (EDA), but we are storing it and stored events still need metadata. Thus envelopes wrap event payloads and add relevant metadata such as the ID of the stream the event belongs to or a timestamp of when the event was stored.

## Event stream
An event stream is a set of ordered events that relate to an aggregate. The ID of a stream is the identifier of the root of the aggregate. The stream is used to replay an aggregate. Events are only appended to but never deleted from an event stream as that would cause inconsistencies and aggregates with a likely incorrect state.

## Version
The is the position of an event in its event stream. Thus versions are always iterated by `1`. Aggregates, events and snapshots have versions and can be ordered.

## Replay
Events can be used to construct by processing them in order. This process is called replay and results in an aggregate.

## Snapshot
Because a replay with large amounts of data can cause a lot of overhead and slow business processes down, snapshots can be introduced. Instead of loading all events for an aggregate, the lastest snapshot and only events with a higher version that that snapshot can be queried and processed during replay. This way the amount of data queried and processed is reduced and the amount of time replaying takes is shortened.

A snapshot is the state of an aggregate at a given stream version. While taking a snapshot the aggregate is serialized and stored with metadata as a snapshot.

## Outbox envelope
When events are appended to the event stream.

## Outbox envelope consumer
## Projection
## Subscriber
