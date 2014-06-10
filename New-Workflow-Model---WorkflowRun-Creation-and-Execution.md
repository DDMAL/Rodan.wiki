# Gather Start Points
* **multiple_resources_start_point** <-- null
* **start_points** <-- []
* for each `resource_assignment` in `resource_assignments[]`
 * if the count of `resource_assignment.resource_list` > 1 
   * **multiple_resources_start_point** <-- `WorkflowJob`
 * else
   * add the associated `WorkflowJob` to **start_points**
* for each `WorkflowJob` that has no `input_port`s and is not already in **start_points**
 * add `WorkflowJob` to **start_points**
* return **start_points** and **multiple_resources_start_point**

# Travers Multi-resource Start Point Graph
* traverse the implicit graph downwards (i.e. `output_port` to `input_port`) from **multiple_resources_start_point** and do the following on each node (in order):
   * if a node (i.e. `WorkflowJob`) has already been visited (i.e. `RunJob`s created)
      * continue and disregard visited node's subtree
   * visit node (i.e. create `RunJob`s)

# Traverse Start Point Graphs
* for each `WorkflowJob` in **start_points**
 * traverse the implicit graph downwards (i.e. `output_port` to `input_port`) and do the following on each node (in order):
   * if a node (i.e. `WorkflowJob`) has already been visited (i.e. `RunJob`s created)
      * continue and disregard visited node's subtree
   * visit node (i.e. create `RunJob`s)



# WorkflowRun Creation

* for each `WorkflowJob` with no `input_ports`
 * create `RunJob` for `WorkflowJob`
* if `WorkflowJob.resource_assignments[]` is not empty
 * **primary_resource_assignment** <-- `WorkflowJob.resource_assignments[0]`
 * if `WorkflowJob.resource_assignments[]` has a `resource_assignment.resource_list` with multiple entries
   * **primary_resource_assignment** <-- that `resource_assignment`
* for each entry A in **primary_resource_assignment**
 * create `RunJob` for `resource_assignment`




# Create `RunJob`s
* if the `WorkflowJob` has an `input_port` that is assigned multiple `Resource`s
 * for each `Resource` in the multiple assignment
   * create new `RunJob`
   * add `Resource` to `RunJob.inputs[]` (setting `input_port` and `resource` accordingly)
   * create new `Resource` (with `origin` set accordingly) and add to `RunJob.outputs[]` (setting `output_port' and `resource` accordingly)
* else if 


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