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

# Traverse Multi-resource Start Point Graph
* traverse the implicit graph downwards (i.e. `output_port` to `input_port`) from **multiple_resources_start_point** and do the following on each node (in order):
   * if a node (i.e. `WorkflowJob`) has already been visited (i.e. Create `RunJob`s)
      * continue and disregard visited node's subtree
   * visit node (i.e. Create `RunJob`s)

# Traverse Start Point Graphs
* for each `WorkflowJob` in **start_points**
 * traverse the implicit graph downwards (i.e. `output_port` to `input_port`) and do the following on each node (in order):
   * if a node (i.e. `WorkflowJob`) has already been visited (i.e. Create `RunJob`s)
      * continue and disregard visited node's subtree
   * visit node (i.e. Create `RunJob`s)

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