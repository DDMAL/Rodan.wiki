# Workflow Specification

* [`Resource`](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---Specification#resource)
* [`Job`](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---Specification#job)
* [`InputPortType`](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---Specification#inputporttype)/[`OutputPortType`](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---Specification#outputporttype)
* [`WorkflowJob`](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---Specification#workflowjob)
* [`InputPort`](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---Specification#inputport)/[`OutputPort`](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---Specification#outputport)
* [`Connection`](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---Specification#connection)
* [`Workflow`](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---Specification#workflow-1)
* [`ResourceAssignment`](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---Specification#resourceassignment)
* [`RunJob`](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---Specification#runjob)
* [`Input`](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---Specification#input)/[`Output`](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---Specification#output)
* [`WorkflowRun`](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---Specification#workflowrun)
* [Examples](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model-Examples)

Note: only those entity parameters that are not intuitively obvious are discussed (for now).

## `Resource`
A `Resource` is any file associated with a Rodan `Project`.  In the past, `Resource`s were simply `Page`s.  However, now it is possible to use any data resource and label it of being a specific type.  This constitutes a `Resource`.

### `resource_type`
A `type` is one of several pre-defined type-labels, pre-defined within Rodan.  For example, types could include different image formats, XML, binary, text formats, etc.  `resource_type`s are not hierarchial - that is, a `resource_type` "greyscale" could refer to any type of image format, such as PNG, BMP. etc.  Furthermore, a `Resource` may reference more than one `resource_type`.

### `origin`
The `origin` field is a reference to the `Output` model associated with the `RunJob` that produced the `Resource`. This can be null, if the `Resource` was uploaded by user, and not produced as an output of a job.

## `Job`
`Job`s are the templates that make up the executable tasks in a `Workflow`.  `Job`s themselves are not executed.  Rather, they are analogous to OOP classes in that they have parameters with well-defined ranges and input/output ports.

(`Job`s are used to create `WorkflowJob`s.  A `WorkflowJob` is an "instance" of a `Job` with `Job.settings[]` values set and associated `input_port`s and `output_port`s.  These are described later.)

#### `settings[]`
These are key/range pairs.  For each key in `settings[]` there is a range of values.  For example, a `Job` may have `settings[threshold: non-negative integer, debug: Boolean]`.  (In a `WorkflowJob`, the `settings[]` become key/value pairs where each key has a value chosen by the user that is within the defined range.) Default values for the `settings[]` must be set in the `Job` model.

*The list of `InputPortTypes` and `OutputPortTypes` associated with a `Job` are serialized with the `Job` object.*
## `InputPortType`
These are the possible `InputPortType` definitions associated with a `Job`.  Each `Job` may have 0 or more `InputPortType`s defined. `InputPortType`s define what kind of data (i.e. `Resource`s) this particular `Job` expects to work with.  Note that the parameters below imply that some inputs may not be needed, or that a particular input may need to be included more than once.
An `InputPortType` has the following fields:

####`job`
The `Job` that this `InputPortType` is associated with.
####`name`
A name unique to the other `InputPortType`s in the `Job`
####`resource_type`
A list of integers which correspond to the types defined in `rodan.settings`.
####`minimum`
The minimum number of `input_port`s of this `input_port_type` a 'WorkflowJob' must use in order to meet the execution requirements
####`maximum`
The maximum number of `input_port`s of this `input_port_type` a `WorkflowJob` may use in order to meet the execution requirements

## `OutputPortType`
These are the possible `OutputPortType` definitions associated with a `Job`.  Each `Job` MUST have 1 or more `OutputPortType`s defined. `OutputPortType`s define what kind of data (i.e. `Resource`s) this particular job will output. An `OutputPortType` has these fields:

####`job`
Foreign key to the `Job` that this `OutputPortType` is associated with.
####`name`
A name unique to the other `OutputPortType`s in the `Job`
####`resource_type`
A list of integers which correspond to the types defined in `rodan.settings`.
####`minimum`
The minimum number of `input_port`s of this `input_port_type` a 'WorkflowJob' must use in order to meet the execution requirements
####`maximum`
The maximum number of `input_port`s of this `input_port_type` a `WorkflowJob` may use in order to meet the execution requirements


## `WorkflowJob`
A `WorkflowJob` is an "instance" of a `Job`.  `WorkflowJob`s connect to other `WorkflowJob`s, and this constitutes the control flow of the associated `Workflow`.  How a `WorkflowJob` connects to another depends on their respective `input_port`s and `output_port`s.

#### `job`
This is the `WorkflowJob`s associated `Job`.  If we consider a `Job` as an OOP class, then a `WorkflowJob` is an OOP instance of that class.  As such, the actual task that a `Job` claims to do will be done in the `WorkflowJob`.

*The list of `InputPort`s and `OutputPort`s associated with a `WorkflowJob` are serialized with the `WorkflowJob` object (i.e. there is an `input_ports[]` field and an `output_ports[]` field in the `WorkflowJobSerializer`).*

## `InputPort`
An `InputPort` is a model consisting of an optional `label` unique to the other `InputPort`s of the `WorkflowJob`, a reference to an `InputPortType` and a reference to a `WorkflowJob`.

####`workflow_job`
Foreign key reference to the associated `WorkflowJob`
####`input_port_type`
Foreign key reference to associated `InputPortType`
####`label`
An optional name unique to the other `InputPort`s in the `WorkflowJob`  (really only for the user) - the default label of an `InputPort` is the name of its associated `InputPortType`

Where an `InputPortType` defined what a `Job` CAN take, an `InputPort` defines what a `WorkflowJob` WILL take when it is executed. 

Note: the number of `InputPort`s for a particular `InputPortType` must be within the associated `InputPortType.minimum` and `InputPortType.maximum` values.

###### Satisfication:
Any given `InputPort` is in one of two states: *satisfied* or *unsatisfied*. An `InputPort` is *satisfied* iff a `Resource` associated with it. `InputPort`s get assigned `Resource`s by being associated with a `Connection` object (see below). Any `WorkflowJob` with one or more *unsatisfied* `InputPort`s is also called *unsatisfied*.

## `OutputPort`
Each `WorkflowJob` MUST have at least one `OutputPort`, although it is not necessary for an `OutputPort` to exist for each `OutputPortType`.

####`workflow_job`
Foreign key reference to the associated `WorkflowJob`
####`output_port_type`
Foreign key reference to associated `OutputPortType`
####`label`
An optional name unique to the other `OutputPort`s in the `WorkflowJob`  (really only for the user) - the default label of an `OutputPort` is the name of its associated `OutputPortType`

Where an `OutputPortType` defined what a `Job` CAN provide, an `OutputPort` defines what a `WorkflowJob` WILL provide when it is finished executing.

## `Connection`
A `Connection` object describes exactly how `WorkflowJob`s are connected together.

#### `input_port`
An `input_port` is a reference to the specific `InputPort` that is on the "input" end of the connection.

#### `input_workflow_job`
This is a reference to the the `WorkflowJob` associated with the `input_port`.

#### `output_port`
The `output_port`, similarly, is the precise `OutputPort` of the outputting `WorkflowJob`..

#### `output_workflow_job`
This is the `WorkflowJob` associated with the `output_port`.

#### `workflow`
A reference to the `Workflow` which the `WorkflowJob`s are a part of.

## `Workflow`
A `Workflow` is a collection of `WorkflowJob`s and a collection of `Resource`s that will serve as input to any unsatisfied `WorkflowJob`s.

In order to be valid, a `Workflow` must have:
* at least one `WorkflowJob` 
* at least one `WorkflowJob` from which it is possible to reach every other `WorkflowJob` in the `Workflow` (treating the `Workflow`'s connections as undirected)
* at least one `Resource` for each initially unsatisfied `input_port`
* at most one initially unsatisfied `input_port` with more than one associated `Resource`

##`ResourceAssignment`
A `ResourceAssignment` assigns `Resource`s to those `InputPort`s that are `unsatisfied` because they receive no input from another `WorkflowJob`'s `OutputPort`s. These are the fields on a `ResourceAssignment`:

####`input_port`
A reference to a specific `InputPort`

####`resources`
A `ManyToMany` field referencing zero or more `Resource`s

####`workflow`
A reference to the `Workflow` where the `ResourceAssignment` drama is unfolding

####`workflow_job`
A reference to the `WorkflowJob` where the `input_port` above is located


## `RunJob`

A `RunJob` is where a `WorkflowJob` gets executed as part of a `WorkflowRun`. The settings specified in the `WorkflowJob` are also kept track of in the `RunJob`. The `RunJob` specifies the exact individual `Resource`s the job is going to be applied to.

 A `RunJob` has several properties:

### `job_settings[]`
The `job_settings` are the settings associated with the `WorkflowJob` that is being executed in the `RunJob`.

### `needs_input`
`needs_input` is a boolean which, if `true`, indicates that the job is interactive. This allows celery to know to wait for input from a user before it tries to execute the job.

*The list of `Input`s and `Output`s associated with a `RunJob` are serialized with the `RunJob` object.*

## `Input`
There must be one `Input` associated with a `RunJob` for each `InputPort` in the `WorkflowJob`. If there is an unsatisfied `InputPort` present, then its `Input` should contain a reference to one of the original `Resource`s associated with the `Workflow`, not an `Output` of another `RunJob`, as is the case otherwise.

####`input_port`
A reference to an `InputPort`
####`resource`
A field containing a reference to the precise `Resource` that this `RunJob` will act on.
####`run_job`
Reference to the `RunJob` that will be executed

## `Output`
An `Output` is the result of performing a job on the specific input `Resource`s. There must be one `Output` for each `OutputPort` in the `RunJob`'s associated `WorkflowJob`.

####`output_port`
A reference to an `OutputPort`
####`resource`
The precise `Resource` that is output by the `RunJob` at the above-referenced `OutputPort`
####`run_job`
A reference to the `RunJob` associated with this `Output`

## `WorkflowRun`
In order for a `Workflow` to be executed, a `WorkflowRun` must be created. The `WorkflowRun` view is where the validity of a `Workflow` is checked. For example, if a user tries to POST a `WorkflowRun` whose associated `Workflow` doesn't have any resources associated with it, Rodan will return a 400 BAD REQUEST response. 


### `workflow`
The `WorkflowRun`'s workflow property is a reference to the `Workflow` object that will be executed.

### `creator`
The `creator` is the `User` who sent the initial POST request to create the `WorkflowRun`.

### `test_run`
I'm actually not sure how test runs will work in the new model. Currently a `True` value here means that the user has to specify one single `Page` to run the workflow on. I guess we'll have to find if there is an input_port that has more than one original `Resource` associated with it and make the user pick one of those to run the test run on.

### `cancelled`
This is a boolean that keeps track of whether the `WorkflowRun` has been cancelled or not.