# Purpose
We need a new workflow model to facilitate:

* branching workflows
* multiple inputs and outputs
* multiple input types and output types

There are a LOT of extra things we could do (e.g. conditional inputs, cyclic workflows, time-based execution), but we're gonna keep it simple for now.

This is the CURRENT model:
![Rodan ERD](https://f.cloud.github.com/assets/163183/445940/c3c581fa-b1c8-11e2-89a6-a5999492a63a.jpg)

# Workflow Specification

## `Job`
`Job`s are the templates that make up the executable tasks in a `Workflow`.  `Job`s themselves are not executed.  Rather, they are analogous to OOP classes in that they have parameters with well-defined ranges and input/output ports.  

(`Job`s are used to create `WorkflowJob`s.  A `WorkflowJob` is an "instance" of a `Job` with `Job.settings[]` values set and associated `input_port`s and `output_port`s.  These are described later.)

### `settings[]`
These are key/range pairs.  For each key in `settings[]` there is a range of values.  For example, a `Job` may have `settings[threshold: INT, debug: BOOLEAN]`.  (In a `WorkflowJob`, the `settings[]` become key/value pairs where each key has a value chosen by the user that is within the defined range.)

### input_port_types[]


-----
