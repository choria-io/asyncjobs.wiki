Tasks have many possible states and the processor will update the task as it traverses the various states.

## Task States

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

[![](https://mermaid.ink/img/pako:eNp9UstuwjAQ_JWVTyCRH-BQiWeBoooCEgfSwzZeiEUSp2u7LUr49zohPNSq9cnamZ0Zj1yISEsSXbFnzGOYL8MM_Om11mgOK4uWnumzDUHwAP1ilL07cnQ6c_r1tHypRrBhZQlGzJpLmLR22N1hEGMmgxxzYrjK1fSa176XmbY2mg9Qow0wrYFZsWCCBeuIjDndI43zXKXKmhKefpsOlYmQJclGcXbeGxLKRGUES8IoJlnC4z-BR1-54h8S81s9vciqj0vkeY0OionXSYibuINqWmYqufQz3J7tbOzSNxO4_OY20GmekCX5er_r99bEqco8o6KWMNr-nfhK_SVSmY8vb9WO9wkaExiLbG_rS7J8bB40PjfWx-igdzuoIVhVpbmESphWLNERqXdEJf03KqpJKGxMKYWi668S-RCKMDt5nstl1ahUVrPwIRJDHYHO6tUxi0TXsqMLaajQf8m0YZ2-AXSx4BQ)](https://mermaid.live/edit#pako:eNp9UstuwjAQ_JWVTyCRH-BQiWeBoooCEgfSwzZeiEUSp2u7LUr49zohPNSq9cnamZ0Zj1yISEsSXbFnzGOYL8MM_Om11mgOK4uWnumzDUHwAP1ilL07cnQ6c_r1tHypRrBhZQlGzJpLmLR22N1hEGMmgxxzYrjK1fSa176XmbY2mg9Qow0wrYFZsWCCBeuIjDndI43zXKXKmhKefpsOlYmQJclGcXbeGxLKRGUES8IoJlnC4z-BR1-54h8S81s9vciqj0vkeY0OionXSYibuINqWmYqufQz3J7tbOzSNxO4_OY20GmekCX5er_r99bEqco8o6KWMNr-nfhK_SVSmY8vb9WO9wkaExiLbG_rS7J8bB40PjfWx-igdzuoIVhVpbmESphWLNERqXdEJf03KqpJKGxMKYWi668S-RCKMDt5nstl1ahUVrPwIRJDHYHO6tUxi0TXsqMLaajQf8m0YZ2-AXSx4BQ)