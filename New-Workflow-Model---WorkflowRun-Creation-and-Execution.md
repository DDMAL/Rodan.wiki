# Get "Singleton" `RunJob`s
* **singleton_workflowjobs** <-- all `WorkflowJob`s
* if there exists a `resource_assignment` in `Workflow.resource_assignments[]` where the size of `resource_list[]` > 1
 * traverse down graph (i.e. from `input_port` to `output_port`); for each node (i.e. `WorkflowJob`) visited, remove it from **singleton_workflowjobs**
* return **singleton_workflowjobs**

# Get "End-point" `WorkflowJob`s
* **endpoint_workflowjobs** <-- []
* for each `WorkflowJob`
 * if an `output_port` is not referenced in `Connections`
   * add `WorkflowJob` to **endpoint_workflowjobs**
* return **endpoint_workflowjobs**

# Create `RunJob`s
*Note: this algorithm assumes a single `Resource` for each `input_port` that gets a `Resource` via a `resource_assignment`.*

* **endpoint_workflowjobs** <-- Get "End-point" `WorkflowJob`s