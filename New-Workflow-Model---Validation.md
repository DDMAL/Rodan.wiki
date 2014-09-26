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