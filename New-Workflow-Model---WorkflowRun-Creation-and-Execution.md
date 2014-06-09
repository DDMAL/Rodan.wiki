# WorkflowRun Creation

* create `WorkflowRun`
* if `Workflow` is not valid
  * return error
* for each `WorkflowJob`
  * if `WorkflowJob` has no `input`s
     * create `RunJob`
  * else if `input`s exist where each `input.resource` field is not null
     * create `RunJob` for each `Resource` combination
  * set notification callback to tell Rodan engine that `RunJob` has completed

# RunJob notification callback
* set state of `RunJob` accordingly
* run "WorkflowRun Execution"

# WorkflowRun Execution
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
  * queue `RunJob` in Celery for execution
  * set `RunJob` state as *queued*