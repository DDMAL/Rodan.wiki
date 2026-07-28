> ⚠️ **Outdated — historical reference only.** This documents the old Cappuccino/Ratatosk client, which was replaced by **rodan-client** (Backbone/Marionette). Kept for history.

The Status pane provides information regarding known running workflows (i.e. those that have been started and have not been finished or terminated in some way), and the status of job servers.

![status](http://i.imgur.com/ALX3Hbu.png)

# Workflow Status
Each row represents a **WorkflowRun**

### Populated by:
* associated **Workflow.name**
* **WorkflowRun.status**

### Events:
- none

### Default:
- none selected


# Server Status
Each row represents a Celery queue.

### Populated by:
* Queue name (name of queue...duh)
* Machine IP (server IP)
* Capacity (queue capacity)