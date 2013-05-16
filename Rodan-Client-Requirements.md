![Rodan Client - Result pane](http://i.imgur.com/JiGbt9U.png)

# Workflows
### Populated by:
* **Workflow.name**
* number of associated **WokflowRun** (maybe)

### Events:
##### Row selection:
* populates 'Runs' view with associated **WorkflowRun**s for the **Workflow**
* populates 'Action' view with associated actions for the **Workflow**

### Default:
* none selected


# Runs
### Populated by:
* **WorkflowRun.name**
* **WorkflowRun.status** (not yet in ERD)

### Events:
##### Row selection:
* populates the 'Pages' view with associated **Page**s
* populates the 'Action' view with associated actions for the **WorkflowRun**

### Default:
* none selected


# Pages
### Populated by:
* **Page.name**
* current **Job.name** associated with **Page**
* current **RunJob.status** associated with **Page**

### Events:
##### Row selection
* populates 'Results' view with associated **RunJob** **Result**
* populates 'Action' view with associated actions

### Default:
- none selected

# Actions
### Populated by:
Context-sensitive area that displays buttons (or "actions") based on (1) which of 'Workflows', 'Runs', or 'Pages' is selected and (2) which element in the respective view is selected.

##### Workflows #####


### Events:
- none

### Default:
- nothing