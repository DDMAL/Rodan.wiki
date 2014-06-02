# Purpose
We need a new workflow model to facilitate:

* branching workflows
* multiple inputs and outputs
* multiple input types and output types

There are a LOT of extra things we could do (e.g. conditional inputs, cyclic workflows, time-based execution), but we're gonna keep it simple for now.

This is the CURRENT model: [Rodan ERD](https://f.cloud.github.com/assets/163183/445940/c3c581fa-b1c8-11e2-89a6-a5999492a63a.jpg)

# Workflow Specification

## `Resource`
A `Resource` is any file associated with a Rodan `Project`.  In the past, `Resource`s were simply `Page`s.  However, now it is possible to use any data resource and label it of being a specific type.  This constitutes a `Resource`.

![Resource](images/Resource.jpg)

### `type`
A `type` is one of several pre-defined type-labels.  For example, types could include different image formats, XML, binary, text formats, etc.  When a `Resource` is associated with a `Project`, its `type` MUST be defined.

## `Job`
`Job`s are the templates that make up the executable tasks in a `Workflow`.  `Job`s themselves are not executed.  Rather, they are analogous to OOP classes in that they have parameters with well-defined ranges and input/output ports.  

(`Job`s are used to create `WorkflowJob`s.  A `WorkflowJob` is an "instance" of a `Job` with `Job.settings[]` values set and associated `input_port`s and `output_port`s.  These are described later.)

![Job](images/Job.jpg)

### `settings[]`
These are key/range pairs.  For each key in `settings[]` there is a range of values.  For example, a `Job` may have `settings[threshold: INT, debug: BOOLEAN]`.  (In a `WorkflowJob`, the `settings[]` become key/value pairs where each key has a value chosen by the user that is within the defined range.)

### `input_port_types[]`
These are the possible `input_port_type` definitions associated with a `Job`.  Each `Job` may have 0 or more `input_port_type`s defined.  An `input_port_type` consists of:

* name (string): a name unique to the other `input_port_type`s in the `Job`
* resource_type (enum): the type of `Resource` the `Job` expects; this coincides with `Resource.type`
* minimum (non-zero integer): the minimum number of `input_port`s of this `input_port_type` a 'WorkflowJob' must use in order to meet the execution requirements
* maximum (non-zero integer): the maximum number of `input_port`s of this `input_port_type` a `WorkflowJob` may use in order to meet the execution requirements

`input_port_type`s define what kind of data (i.e. `Resource`s) this particular `Job` expects to work with.  Note that the parameters above imply that some inputs may not be needed, or that a particular input must be included more than once.

### `output_port_types[]`
These are the possible `output_port_type` definitions associated with a `Job`.  Each `Job` MUST have 1 or more `output_port_type`s defined.  An `output_port_type` consists of:

* name (string): a name unique to the other `output_port_type`s in the `Job`
* resource_type (enum): the type of `Resource` the `Job` expects; this coincides with `Resource.type`

`output_port_type`s define what kind of data (i.e. `Resource`s) this particular job will output.