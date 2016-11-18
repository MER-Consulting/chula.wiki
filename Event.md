# Events
* Events carry information about a changed state in an Aggregate.
* Events are domain objects.
* Events inherit `MER.Chula.Domain.EventBase`.
* Events expose read-only properties.
* Events are immutable.
* Events should not contain logic.
* Infrastructure is responsible for serialization, transmission and persistence of events.
