# WorkflowRun Creation

*Note: this is almost identical to the `Workflow` Validation algorithm in [[New-Workflow-Model---Validation]].*

if the number of WorkflowJobs is 0
return Error
multiple_resources_found <-- False
start_points <-- []
for each resource_assignment in resource_assignments[]
if the count of resource_assignment.resource_list > 1
if multiple_resources_found == True
return Error
multiple_resources_found <-- True
for each resource in resource_assignment.resource_list
if the Resource cannot be found in the Workflow
return Error
if the associated input_port cannot be found
return Error
add the associated WorkflowJob to start_points
for each WorkflowJob that has no input_ports and is not already in start_points
add WorkflowJob to start_points
for each WorkflowJob in start_points
traverse the implicit graph downwards (i.e. output_port to input_port) and do the following on each node (in order):
if a node (i.e. WorkflowJob) has already been visited from the current start_point WorkflowJob
return Error
if a node (i.e. WorkflowJob) has already been visited
continue and disregard visited node's subtree
if a node (i.e. WorkflowJob) visit returns Error
return Error
if there exists a WorkflowJob or Connection that has not been visited
return Error
return True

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