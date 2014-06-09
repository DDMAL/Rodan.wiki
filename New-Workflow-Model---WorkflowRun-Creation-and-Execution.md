# WorkflowRun Creation

* create `WorkflowRun`
* if `Workflow` is not valid
  * return error
* **runjobs_ready** <- []
* **runjobs_notready** <- []
* for each `WorkflowJob`
  * create `RunJob`
  * if `RunJob` has no `input`s
     * add `RunJob` to **runjobs_ready**
  * else if `RunJob.input`s exist where each `input.resource` field is not null
     * create `RunJob` for each `Resource` combination
     * add `RunJob` to **runjobs_ready**
  * else
     * add `RunJob` to **runjobs_notready**
* for each `RunJob` in **runjobs_ready**
 