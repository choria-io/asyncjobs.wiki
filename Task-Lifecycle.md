A task is the basic item of work that is scheduled and processed by a Handler.

## Task Storage

Tasks are stored in NATS JetStream in a Stream called `CHORIA_AJ_TASKS`. Every Task is stored in a subject keyed by it's ID `CHORIA_AJ.T.<TASK ID>`.

Task storage defaults to being File based and non replicated with no limits on the number of Tasks or how long they are retained. It's recommended that an appropriate retention time is set as detailed below.

On a new setup the Task storage can be initialized with different defaults:

```
$ ajc tasks initialize --retention 1h --memory --replicas 1
Tasks Storage:

         Entries: 0 @ 0 B
    Memory Based: true
        Replicas: 1
  Archive Period: 1h0m0s
```

In code this can be done first time a client starts:

```go
client, err := asyncjobs.NewClient(
        asyncjobs.NatsContext("AJC"), 
        asyncjobs.MemoryStorage(), 
        asyncjobs.StoreReplicas(1), 
        asyncjobs.TaskRetention(time.Hour))
```

Once created the Retention period can be adjusted:

```
$ ajc tasks configure 5h
Tasks Storage:

         Entries: 0 @ 0 B
    Memory Based: true
        Replicas: 1
  Archive Period: 5h0m0s
```

## Task States

Tasks have many possible states and the processor will update the task as it traverses the various states.

|State|Description|
|-----|-----------|
|`TaskStateUnknown`|No state is set in the task, uninitialised or corrupt task|
|`TaskStateNew`|A brand new task, either never processed or possibly not enqueued|
|`TaskStateActive`|A task that is being handled by a handler|
|`TaskStateRetry`|A task that had a previous failure and is now scheduled for later retry|
|`TaskStateExpired`|A task that was attempted to be processed but at that time it exceeded its deadline|
|`TaskStateTerminated`|A handler returned an `ErrTerminateTask` error and so will not be retried again|
|`TaskStateCompleted`|Succesful completed task|
|`TaskStateQueueError`|Task was created but the Work Queue entry could not be made|

Some termination states like when a Queue is configured to only keep taskes for 5 Hours but a task has had no processor for that entire period will not be reflected in the task state - the task will simply be orphaned.

## Flow Diagram

[![](https://mermaid.ink/img/pako:eNp9UstOwzAQ_JWVT0UiP9ADUtsEaKkQ0Eo9NByWeEOsPBzWNg8l_XecNH0IBD5ZO7Mz45EbkWhJYixeGesM1mFcgT-T0RpNvrJo6Z4-LiAIrmDaRNWbI0e7PWfaT9vHbgQbVpYgYtbcwu0oxXGKQYaVDGqsieEo19N73sW5zHy00ZxDjw7AvAcWzQMTPLBOyJjdOTI4L1WprGnh7rdpqEyCLEkOiov9XkgoC1URPBEmGckWbv4JHH3Win9ILE_1TBKr3g-Rlz06a269TkE8xJ1107ZSxaGfcLu3s5krX0zg6pPbTJd1QZYkPJ8v-8U1cakqT-m4LUTbvyMfqfKnSOd-fXisdvxaoDGBscj2tP5Elr-GF13vK5tikus0hR6CVdeaK6iFeccSl6L0jqik_0dNN4mFzaikWIz9VSLnsYirnee5WnaVSmU1Cx-iMHQp0Fm9-qoSMbbs6EAKFfo_WQ6s3TcLF-Au)](https://mermaid.live/edit/#pako:eNp9UstOwzAQ_JWVT0UiP9ADUtsEaKkQ0Eo9NByWeEOsPBzWNg8l_XecNH0IBD5ZO7Mz45EbkWhJYixeGesM1mFcgT-T0RpNvrJo6Z4-LiAIrmDaRNWbI0e7PWfaT9vHbgQbVpYgYtbcwu0oxXGKQYaVDGqsieEo19N73sW5zHy00ZxDjw7AvAcWzQMTPLBOyJjdOTI4L1WprGnh7rdpqEyCLEkOiov9XkgoC1URPBEmGckWbv4JHH3Win9ILE_1TBKr3g-Rlz06a269TkE8xJ1107ZSxaGfcLu3s5krX0zg6pPbTJd1QZYkPJ8v-8U1cakqT-m4LUTbvyMfqfKnSOd-fXisdvxaoDGBscj2tP5Elr-GF13vK5tikus0hR6CVdeaK6iFeccSl6L0jqik_0dNN4mFzaikWIz9VSLnsYirnee5WnaVSmU1Cx-iMHQp0Fm9-qoSMbbs6EAKFfo_WQ6s3TcLF-Au)