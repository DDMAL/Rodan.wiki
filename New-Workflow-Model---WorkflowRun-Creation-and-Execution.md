# WorkflowRun Creation

This assumes the `Workflow` is valid.

* **workflowjob_refs** <-- references to all `WorkflowJob`s (array)
* **satisfied_workflowjobs** <-- []
* while **workflowjob_refs** is not empty
 * for each `WorkflowJob` in **workflowjob_refs** 
   * if `WorkflowJob` has no `input_port`s or `WorkflowJob`s `input_port`s are all satisfied (i.e. the `input` is listed in the `resource_assignments` or an `output` has been created from an earlier `RunJob`)
       * create `RunJob`s for all possible `input` combinations
       * remove `Workflow` from **workflowjob_refs**
       * add `Workflow` to **satisfied_workflowjobs**

*Note: the implementation of this algorithm will have to keep track of what `output`s are available so as to check whether a potential `RunJob`'s `input`s are.  It might be wise to have a temporary 2D array that maps a `Workflow` to its associated `RunJob`s.*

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