Lifecycle events are small JSON messages that are published to notify about various stages of processing and the life of a client.

Today the only event we support is one notifying about changes in Task State but more will be added. In future we will support emitting Cloud Event standard events.

Events are not guaranteed to be delivered and are not persisted, they are informational. While you can use them to build a kind of coupled system of waiting for a task to complete you should not rely on these events to be delivered in 100% of cases.

## Event Types

Each event has a type like `io.choria.asyncjobs.v1.task_state` aka `asyncjobs.TaskStateChangeEventType` that can help with parsing and routing of events through other systems.

## Parsing an event

We provide a helper to parse any supported event and to process them using the common go type switch pattern.

```go
// subscribe to all events
sub, err := nc.SubscribeSync(asyncjobs.EventsSubjectWildcard)
panicIfErr(err)

for {
	msg, err := sub.NextMsg(time.Minute)
	panicIfErr(err)

	event, kind, err := asyncjobs.ParseEventJSON(msg.Data)
	panicIfErr(err)

	switch e := event.(type) {
	case asyncjobs.TaskStateChangeEvent:
		// handle task state change event

	default:
		// logs the io.choria.asyncjobs.v1.task_state style task type
		log.Printf("Unknown event type %s", kind)
	}
}
```

## `TaskStateChangeEvent`

This event type is published for any state change of a Task, using it you can watch a task by ID or all tasks.

These events are published to `CHORIA_AJ.E.task_state.*` with the last token being the Job ID.

On the wire the messages look like here, with timestamps being in UnixNanos

```json
{
  "task_id": "24m5b1DarUGFZYz6SN6A1rAbeuo",
  "state": "complete",
  "tries": 1,
  "queue": "DEFAULT",
  "task_type": "email:new",
  "task_age": 6490159,
  "event_id": "24m5b2kvgOHl8Fw8Ytoc0apsHEc",
  "type": "io.choria.asyncjobs.v1.task_state",
  "timestamp": 1644222988000000000
}
```