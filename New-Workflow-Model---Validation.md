Only *valid* `Workflow`s can be used to create `WorkflowRun`s. In order to be valid, a `Workflow` must have all its elements (`WorkflowJob`, `InputPort`, `OutputPort`, `Connection`, `ResourceAssignment`) valid, and its *workflow graph* valid.

1. For any `WorkflowJob` in the `Workflow`:
 * it has at least one `OutputPort`
 * the number of its `InputPort` and `OutputPort` should satisfy the requirements of `InputPortType` and `OutputPortType` of corresponding `Job`
 * each field in its `setting` should satisfy the requirements of the corresponding `Job`

2. For any `InputPort` in the `Workflow`:
 * it should be connected to only one `Connection` or `ResourceAssignment`

3. `OutputPort`s do not need validation.

4. For any `Connection` that connects two `WorkflowJob`s in the `Workflow`:
 * the `resource_type` of related `OutputPort` should agree with `InputPort`

5. For any `ResourceAssignment` that connects to a `WorkflowJob` in the `Workflow`:
 * its associated `Resource`s should be in the same project as `Workflow`, and with `processed=True`
 * it has at least one associated `Resource`
 * the resource type of related `InputPort` should agree with assigned resources

6. And globally, there is at most one `ResourceAssignment` associated with two or more `Resource`s.

7. Finally, the *workflow graph* should:
 * be nonempty (have at least one `WorkflowJob`)
 * be connected, i.e., from any `WorkflowJob` it is possible to reach every other `WorkflowJob` in the `Workflow` (treating the `Workflow`'s connections as undirected)
 * have no cycles.



# Validation Algorithm
`WorkflowJob` Validation
---
* if there exists 0 `output_port`s
 * return Error 
* for each `input_port_type` of the associated `Job`
 * if the number of `input_port`s does not meet the `input_port_type` requirements
   * return Error
* for each `setting` of the associated `Job`'s `settings[]`
 * if the associated `WorkflowJob` `setting` DNE or its value is outside the specified range or is not of the correct type
   * return Error
* return True

`WorkflowJob` "visit"
---
* if `WorkflowJob` is not *valid*
 * return Error
* for each `input_port`
  * if there exists a `Connection` that satisfies the `input_port`
    * if the `Connection` has been visited
      * return Error
    * visit `Connection`
  * else if there exists a `resource_assignment` that satisfies the `input_port`
    * if the `resource_assignment` has been visited
      * return Error
    * visit `resource_assignment`
  * else
    * return Error
* `WorkflowJob` has been visited
* return True  

`Workflow` Validation
---
* if the number of `WorkflowJob`s is 0
 * return Error
* **multiple_resources_found** <-- False
* **start_points** <-- []
* for each `resource_assignment` in `resource_assignments[]`
  * if the count of `resource_assignment.resource_list` > 1 
    * if **multiple_resources_found** == True
      * return Error
     * **multiple_resources_found** <-- True
 * for each `resource` in `resource_assignment.resource_list`
   * if the `Resource` cannot be found in the `Project`
     * return Error
 * if the associated `input_port` cannot be found
   * return Error
 * add the associated `WorkflowJob` to **start_points**
* for each `WorkflowJob` that has no `input_port`s and is not already in **start_points**
 * add `WorkflowJob` to **start_points**
* for each `WorkflowJob` in **start_points**
   * traverse the implicit graph downwards (i.e. `output_port` to `input_port`) and do the following on each node (in order):
      * if a node (i.e. `WorkflowJob`) has already been visited from the current **start_point** `WorkflowJob`
         * return Error
      * if a node (i.e. `WorkflowJob`) has already been visited
         * continue and disregard visited node's subtree
     * if a node (i.e. `WorkflowJob`) visit returns Error
        * return Error
* if there exists a `WorkflowJob` or `Connection` that has not been visited
 * return Error
* return True