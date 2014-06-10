# Identify "Singleton" `RunJob`s
* **singleton_workflowjobs** <-- all `WorkflowJob`s
* if there exists a `resource_assignment` in `Workflow.resource_assignments[]` where the size of `resource_list[]` > 1
 * traverse down graph (i.e. from `input_port` to `output_port`); for each node (i.e. `WorkflowJob`) visited, remove it from **singleton_workflowjobs**
* return **singleton_workflowjobs**