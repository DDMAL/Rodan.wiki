A `Workflow` is considered *valid* if:

In order to be valid, a `Workflow` must have:

* at least one `WorkflowJob`
* at least one WorkflowJob from which it is possible to reach every other `WorkflowJob` in the `Workflow` (treating the `Workflow`'s connections as undirected)
* at least one `Resource` for each *unsatisfied* `input_port`
* at most one initially `unsatisfied` `input_port` with more than one associated `Resource`.

Only *valid* `Workflow`s can be used to create `WorkflowRun`s.

# Validation Algorithm

* For each `WorkflowJob`:
**  asdf
**  asdf