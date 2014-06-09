# WorkflowRun Creation

* create `WorkflowRun`
* if `Workflow` is not valid
  * return error
* for each `WorkflowJob`
  * create `RunJob`
  * if `RunJob` has no `input`s
     * set state *ready*
  * else if `input`s exist where each `input.resource` field is not null
     * create `RunJob` for each `Resource` combination
     * set state *ready*
  * else
     * set state *not ready*
  * set notification callback to tell Rodan engine that `RunJob` has completed

# RunJob notification callback
* set state of `RunJob` accordingly
* if number of `RunJob`s with state *not ready* == 0
 * `WorkflowRun` completed
 * return
* for each `RunJob` in `WorkflowRun` with state *not ready*
 * **ready** <-- True
 * for each `input` where `port` is not null
   * if associated `output` has not been created in finished `RunJob`
      * **ready** <-- False
      * break
 * if **ready**
   * set state of `RunJob` to *ready*

# WorkflowRun Execution
* for each `RunJob` in `WorkflowRun` with state *ready*
  * queue `RunJob` in Celery for execution
  * set `RunJob` state as *queued*