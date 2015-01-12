After creating a `WorkflowRun` with `RunJob`s, `Input`s, `Output`s and `Resource`s, its execution immediately starts.

## Behind the Scene

Rodan jobs are not running in Django thread. Instead, Django thread sends message to Celery thread, so task running does not block Django processing HTTP requests. (In fact, there may be multiple Celery worker threads. Here I simplify the concept with "Celery thread".)

The message sending is based on a message queue (in our case RabbitMQ). Both Django and Celery thread can put messages into the queue, but only can Celery thread take out messages.

[[images/workflow_execution__message_queue.png]]


## Master Task

Master task is the only entrance to execute Rodan jobs. It runs purely in Celery thread.

Master task takes a single parameter `workflow_run_id`. It first checks database to find `RunJob`s that are ready to run, i.e., the resources of `Input`s are all produced by previous `RunJob`s in the `WorkflowRun`, AND have received user's input (for interactive jobs, see below). Then it calls all runnable `RunJob`s and chains another Master task. At the end of execution, Master task cannot find any more runnable `RunJob`, and will return without calling any jobs.

A simple example:

[[images/workflow_execution__simple_example.png]]

## Interactive Jobs

An interactive job has the flag `needs_input=True`. But it is not ready for manual processing until all its `Input`s are ready, when its another flag `ready_for_input` is set to `True`.

Workflow execution stops when it meets interactive jobs, and it is the time that user should provide job settings through interactive view. The `needs_input` and `ready_for_input` will be set to `False` once its settings are provided, and Master task will be called again.

[[images/workflow_execution__simple_interactive.png]]


## RunJob status and celery task ID

A RunJob could have one of the following statuses:

[[images/workflow_execution__runjob_status.png]]

Its celery task ID is only assigned after putting into the Celery queue.


## Execution cancelling

Cancelling an execution is by PATCHing `{cancelled: True}`. Django thread will terminate all running `RunJob`s, changing the statuses of running and not_running `RunJob`s to `CANCELLED`.


## Test dummy workflow

Test is based on dummy jobs -- one automatic and one manual. They basically copy one of the input to all outputs. If a string "fail" is in the input, the job will fail by raising an exception.

[[images/workflow_execution__complex.png]]