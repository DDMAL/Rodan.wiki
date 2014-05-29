# Purpose
We need a new workflow model to facilitate:

* branching workflows
* multiple inputs and outputs
* multiple input types and output types

There are a LOT of extra things we could do (e.g. conditional inputs, cyclic workflows, time-based execution), but we're gonna keep it simple for now.

This is the CURRENT model:
![Rodan ERD](https://f.cloud.github.com/assets/163183/445940/c3c581fa-b1c8-11e2-89a6-a5999492a63a.jpg)

## Jobs and Input/Output Ports
Originally, `Job.input_types` specified types of image formats that are accepted.  I suggest we change this to `Job.input_ports`.  So, what's an `input_port`?

### `input_ports`

An `input_port` is just a tuple that has two things:
* `resource_type` (type list)
* `name` (unique to the particular `Job.input_ports` to which it is associated)
* `multiple` (true|false)

### `output_ports`

An `output_port` is similar to an `input_port` (except it's associated with output rather than input...duh).

* `resource_type` (type list)
* `name` (unique to the particular `Job.input_ports` to which it is associated)
* `multiple` (true|false)

The `name` is obvious.  The `resource_type` must be one of a pre-defined list that is defined in the workflow system.  For example, this list could include:

* XML
* image file types
* audio file types
* JSON

Note that the `resource_type` is merely.  That is, an `input_port` doesn't know what an XML file IS; rather, it knows that it needs to intake a resource that is of type XML.

`multiple` means that the particular `Job` may have more than one of the provided `input_port` or `output_port` defined when creating the `Workflow`.  For example, a segmentation job may produce X number of different segments, each requiring a different Job to process them.  So, the segmentation job will need multiple outputs.  Also, these different segments will have to be recompiled into one image after they are each individually processed.  So, a compile job might exist that takes in multiple inputs.

### `Resource`

A `Resource` would be any file that a `RunJob` can input or output.  `Resource`s have:

* `resource_type`
* `uuid`

For example, in the current model, a `Page` is (somewhat) analogous to a `Resource`.  For the new model, we can move beyond simple image files as `Resource`s (although I imagine the bulk of our work will be done with images, naturally).

When adding a `Resource` to a `Project`, a `resource_type` must be associated with it.  This could be automatically done by Rodan OR manually defined by the user (I think we should offer this option).

![Example Jobs](images/jobs.jpg)

![Example Workflow](images/workflow.jpg)

## Workflow Execution



## Celery