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

[![](https://mermaid.ink/img/pako:eNp9UkFOwzAQ_MrKpyKRD_SA1DYFWioEtFIPhMMSb4jVJA5rG6iS_B0nTdoKBD5ZO7Mz45ErEWtJYizeGMsUNmFUgD-T0QbNbm3R0j19XkAQXMG0mhfvjhw1B860m9aP7Qi2rCzBnFlzDbejBMcJBikWMiixJIajXEfveBfnMovRVvMOOrQHFh2wrB6Y4IF1TMY050jvvFK5sqaGu9-moTIxsiTZKy4PeyGhzFRB8EQYpyRruPkn8PyrVPxDYnWqZxJb9TFEXnXorLr1OhlxH3fWTutCZUM_4fPBzqYufzWBK09uM52XGVmSL-e7fm9DnKvCM1pqDfPnvxMfqb9EWvPr4a3a8VuGxgTGItvT-hNZ3vcPuj40NsV4p5MEOgjWbWkuoxoWLUtcitw7opL-G1XtJBI2pZwiMfZXibyLRFQ0nudK2TYqldUsfIjM0KVAZ_V6X8RibNnRQAoV-i-Z96zmG2Up4A4)](https://mermaid.live/edit#pako:eNp9UkFOwzAQ_MrKpyKRD_SA1DYFWioEtFIPhMMSb4jVJA5rG6iS_B0nTdoKBD5ZO7Mz45ErEWtJYizeGMsUNmFUgD-T0QbNbm3R0j19XkAQXMG0mhfvjhw1B860m9aP7Qi2rCzBnFlzDbejBMcJBikWMiixJIajXEfveBfnMovRVvMOOrQHFh2wrB6Y4IF1TMY050jvvFK5sqaGu9-moTIxsiTZKy4PeyGhzFRB8EQYpyRruPkn8PyrVPxDYnWqZxJb9TFEXnXorLr1OhlxH3fWTutCZUM_4fPBzqYufzWBK09uM52XGVmSL-e7fm9DnKvCM1pqDfPnvxMfqb9EWvPr4a3a8VuGxgTGItvT-hNZ3vcPuj40NsV4p5MEOgjWbWkuoxoWLUtcitw7opL-G1XtJBI2pZwiMfZXibyLRFQ0nudK2TYqldUsfIjM0KVAZ_V6X8RibNnRQAoV-i-Z96zmG2Up4A4)