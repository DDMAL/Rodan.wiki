A `Workflow` is considered *valid* if:

In order to be valid, a `Workflow` must have:

* at least one `WorkflowJob`
* at least one WorkflowJob from which it is possible to reach every other `WorkflowJob` in the `Workflow` (treating the `Workflow`'s connections as undirected)
* at least one `Resource` for each *unsatisfied* `input_port`
* at most one initially `unsatisfied` `input_port` with more than one associated `Resource`.

Only *valid* `Workflow`s can be used to create `WorkflowRun`s.

# Validation Algorithm
`WorkflowJob` Validation
---
* if there exists 0 `output_port`s
 * return *invalid* 
* for each `input_port_type` of the associated `Job`
 * if the number of `input_port`s does not meet the `input_port_type` requirements
   * return *invalid*
* for each `setting` of the associated `Job`'s `settings[]`
 * if the associated `WorkflowJob` `setting` DNE OR its value is outside the specified range OR is not of the correct type
   * return *invalid*
* return *valid*

`Workflow` Validation
---
* if the number of `WorkflowJob`s is 0
 * return *invalid*
* for each `WorkflowJob`
 * if the `WorkflowJob` is not *valid*
   * return *invalid*
 * for each `input_port` in the `WorkflowJob`
   * if the `input_port` has no associated `Connection` OR no associated entry in the `resource_assignment`
 * if the `WorkflowJob` has an `output_port` with no associated `input_port`, associate it with **child_list**
* 
