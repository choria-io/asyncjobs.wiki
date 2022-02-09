Typically, and for best performance, you implement your handlers in Go and compile them into the binary.

In order to support other programming languages we also support calling out over NATS in a [Request-Reply](https://docs.nats.io/nats-concepts/core-nats/reqreply) fashion to a service that can be programmed in any language.

## Registering with the Router

```go
client, _ := asyncjobs.NewClient(asyncjobs.NatsConn(nc), asyncjobs.BindWorkQueue("EMAIL"))

router := asyncjobs.NewTaskRouter()
router.RequestReply("email:new", client)

client.Run(router)
```

Here we register with the Router that tasks of type `email:new` should be handled via Request-Reply.

## Protocol

We implement a light-weight JSON + Headers protocol to communicate with remote services. They support returning errors including the `ErrTerminateTask` behavior.

### Tasks

A request for a Task Handler will have these headers:

|Header|Value|
|------|-----|
|`AJ-Content-Type`|`application/x-asyncjobs-task+json`|
|`AJ-Handler-Deadline`|`2009-11-10T23:00:00Z`|

The content-type is same for all Tasks, the Deadline is a UTC timestamp indicating by what time the remote service has to complete handling the task to avoid timeouts.

The body is simply a JSON format `Task`.

Responses from your service can have these headers:

|Header|Description|
|------|-----------|
|`AJ-Error`|Indicates an error was encountered, the value is set as task error|
|`AJ-Terminate`|Terminates the task via `ErrTerminateTask`, the value will be set as additional text in the error|

The body of your response is taken and stored with the Task unmodified.