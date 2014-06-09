# WorkflowRun Creation

*Note: this is almost identical to the `Workflow` Validation algorithm in [[New-Workflow-Model---Validation]].*

* if `Workflow` is not valid
 * return Error

* **satisfied_workflowjobs** <-- []
* for each `WorkflowJob` that has no `input_port`s
 * add `WorkflowJob` to **satisfied_workflowjobs**
* for each `WorkflowJob` whose `input_port`s are all satisfied by `resource_assignment`s
 * add `WorkflowJob` to **satisfied_workflowjobs**
 * if this `WorkflowJob` has an `input_port` that is assigned a collection of `Resource`s
   * **satisfied_workflowjobs** <-- this `WorkflowJob`

* for each `WorkflowJob` in **start_points**
 * traverse the implicit graph downwards (i.e. `output_port` to `input_port`) and do the following on each node (in order):
   * if a node (i.e. WorkflowJob) has already been visited
       * continue traversal, disregarding visited node's subtree
   * visit the node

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