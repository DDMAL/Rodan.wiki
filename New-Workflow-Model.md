# Purpose
We need a new workflow model to facilitate:

* branching workflows
* multiple inputs and outputs
* multiple input types and output types

There are a LOT of extra things we could do (e.g. conditional inputs, cyclic workflows, time-based execution), but we're gonna keep it simple for now.

This is the CURRENT model: [Rodan ERD](https://f.cloud.github.com/assets/163183/445940/c3c581fa-b1c8-11e2-89a6-a5999492a63a.jpg)

# Workflow Specification

Note: only those entity parameters that are not intuitively obvious are discussed (for now).

## `Resource`
A `Resource` is any file associated with a Rodan `Project`.  In the past, `Resource`s were simply `Page`s.  However, now it is possible to use any data resource and label it of being a specific type.  This constitutes a `Resource`.

![Resource](images/Resource.jpg)

### `type`
A `type` is one of several pre-defined type-labels.  For example, types could include different image formats, XML, binary, text formats, etc.

## `Job`
`Job`s are the templates that make up the executable tasks in a `Workflow`.  `Job`s themselves are not executed.  Rather, they are analogous to OOP classes in that they have parameters with well-defined ranges and input/output ports.  

(`Job`s are used to create `WorkflowJob`s.  A `WorkflowJob` is an "instance" of a `Job` with `Job.settings[]` values set and associated `input_port`s and `output_port`s.  These are described later.)

![Job](images/Job.jpg)

### `settings[]`
These are key/range pairs.  For each key in `settings[]` there is a range of values.  For example, a `Job` may have `settings[threshold: non-negative integer, debug: Boolean]`.  (In a `WorkflowJob`, the `settings[]` become key/value pairs where each key has a value chosen by the user that is within the defined range.)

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

## `WorkflowJob`
A `WorkflowJob` is an "instance" of a `Job`.  `WorkflowJob`s connect to other `WorkflowJob`s, and this constitutes the control flow of the associated `Workflow`.  How a `WorkflowJob` connects to another depends on their respective `input_port`s and `output_port`s.

![WorkflowJob](images/WorkflowJob.jpg)

### `job`
This is the `WorkflowJob`s associated `Job`.  If we consider a `Job` as an OOP class, then a `WorkflowJob` is an OOP instance of that class.  As such, the actual task that a `Job` claims to do will be done in the `WorkflowJob`.

### `settings[]`
These are key/value pairs that correspond to the associated `Job`'s `settings[]`.  For example, suppose we have `Job A` with `settings[]`s defined as follows:

* threshold: non-negative integer
* debug: Boolean.

A `WorkflowJob` with its `job` parameter set to `Job A`'s uuid (or however `WorkflowJob`s will point to their associated `Job`s) could have `settings[]` as follows:

* threshold: 10
* debug: true.

The `WorkflowJob.settings[]` must contain a key/value pair for each corresponding entry in the associated `Job.settings[]`.

### `input_ports[]`
`input_ports[]` is the array of `input_port`s.  An `input_port` is simply a duple consisting of an optional `label` unique to the other `input_port`s of the `WorkflowJob` and a reference to an `input_port_type` of the associated `Job`.

* label (string): an optional name unique to the other `input_port`s in the `WorkflowJob`  (really only for the user)
* input_port_type (ref): reference to associated `input_port_type`

Where an `input_port_type` defined what a `Job` CAN take, an `input_port` defines what a `WorkflowJob` WILL take when it is executed. 

Note: the number of `input_port`s for a particular `input_port_type` must be within the associated `Job.minimum` and `Job.maximum` values.

###### Satisfication:
Any given `input_port` is in one of two states: *satisfied* or *unsatisfied*. A satisfied `input_port` has at least one `Resource` associated with it, while an unsatisfied one has no `Resource`s. Any `WorkflowJob` with one or more unsatisfied `input_port`s is also called unsatisfied.

### `output_ports[]`
`output_ports[]` is the array of `output_port`s.  Each `WorkflowJob` MUST have at least one `output_port`, although it is not necessary for an `output_port` to exist for each `output_port_type`.  An `output_port` is simply a duple consisting of a `label` unique to the other `output_port`s of the `WorkflowJob` and a reference to an `output_port_type` of the associated `Job`.

* label (string): an optional name unique to the other `output_port`s in the `WorkflowJob` (also only for the user)
* input_port_type (ref): reference to associated `output_port_type`

Where an `output_port_type` defined what a `Job` CAN provide, an `output_port` defines what a `WorkflowJob` WILL provide when it is finished executing.

## `Workflow`
A `Workflow` is a collection of `WorkflowJob`s and a collection of `Resource`s that will serve as input to any unsatisfied `WorkflowJob`s.

A `Workflow` must:
* not have more than one initially unsatisfied `input_port` with multiple (more than one) associated `Resource`s
* contain at least one `WorkflowJob` 
* contain at least one `WorkflowJob` from which every other `WorkflowJob` in the `Workflow` is [reachable](http://en.wikipedia.org/wiki/Reachability)
* have at least one `Resource` for each initially unsatisfied `input_port`



## `RunJob`
A `RunJob` is where a `WorkflowJob` gets executed as part of a `WorkflowRun`. The settings specified in the `WorkflowJob` are kept track of in the `RunJob`. The `RunJob` specifies the exact individual resources the job is going to be applied to. A `RunJob` has several properties:

### job_settings
The job_settings are the settings associated with the `WorkflowJob` that is being executed in the `RunJob`.

### needs_input
needs_input is a boolean which, if `true`, indicates that the job is interactive. This allows celery to know to wait for input from a user before it tries to execute the job.

### inputs
The `input`s of a `RunJob` are the resources associated with that particular `RunJob`. There must be one `input` in the `RunJob` for each `input_port` in the `WorkflowJob`. If there is an unsatisfied `input_port` present, then its `input` should be one of the original resources associated with the `Workflow`, not an `output` of another `RunJob`, as is the case otherwise.

### outputs
A  `RunJob`'s `output`s are the results of performing a job on the specific `input` resources. There must be one `output` for each `output_port` in the `RunJob`'s associated `WorkflowJob`.

# `Job` Example
Suppose we have two images from a [table-book](http://en.wikipedia.org/wiki/Table-book) we would like to process.  For our example, this will include:

1. binarization
1. border cropping (manual)
1. segmentation (manual)
1. classification for lute tablature
1. classification for voice

Let's assume that these tasks can be taken care of by five different jobs.

## Binarization
* name: binarization
* description: Given a colour PNG, returns a onebit PNG.
* interactive: false
* settings: 

key | range
----|------
threshold | non-negative integer

* input_port_types:

name | resource_type | minimum | maximum
----|------|----|----
image | image_png_color  | 1 | 1

* output_port_types:

name | resource_type
----|------
image | image_png_onebit

## Border Cropping
* name: border_cropping
* description: Given a onebit PNG, an interactive job is launched that allows to mask a square of the given image, leaving the remaining border white.
* interactive: true
* settings: none
* input_port_types:

name | resource_type | minimum | maximum
----|------|----|----
image | image_png_onebit  | 1 | 1

* output_port_types:

name | resource_type
----|------
image | image_png_onebit

## Segmentation
* name: segmentation
* description: Given a onebit PNG, an interactive job is launched that allows the user to denote areas of the image with one of three labels.  The possible labels are "lute", "voice", and "perc".
* interactive: true
* settings: none
* input_port_types:

name | resource_type | minimum | maximum
----|------|----|----
image | image_png_onebit  | 1 | 1

* output_port_types:

name | resource_type
----|------
lute | image_png_onebit
voice | image_png_onebit
perc | image_png_onebit

## Lute Tab Classification
* name: classification_lute_tab
* description: Given a onebit PNG and XML classifier file for lute tab, returns an XML classifier result file.
* interactive: false
* settings: none
* input_port_types:

name | resource_type | minimum | maximum
----|------|----|----
image | image_png_onebit  | 1 | 1
classifier | xml  | 1 | 1

* output_port_types:

name | resource_type
----|------
classifier_result | xml

## Voice Classification
* name: classification_voice
* description: Given a onebit PNG and XML classifier file for voice, returns an XML classifier result file.
* interactive: false
* settings: none
* input_port_types:

name | resource_type | minimum | maximum
----|------|----|----
image | image_png_onebit  | 1 | 1
classifier | xml  | 1 | 1

* output_port_types:

name | resource_type
----|------
classifier_result | xml

# `Workflow` Example
Given the above jobs, we can construct the appropriate `WorkflowJobs` which will then form a complete `Workflow`.

![Workflow Example](images/workflow_jobs.jpg)

## WorkflowJob 1

![WorkflowJob 1](images/WorkflowJob1.jpg)

* job: binarization
* settings: none
* input_ports:

label | input_port_type
----|------
input1-1 | image

* output_ports:

label | output_port_type
----|------
output1-1 | image

## WorkflowJob 2

![WorkflowJob 2](images/WorkflowJob2.jpg)

* job: border_cropping
* settings: none
* input_ports:

label | input_port_type
----|------
input2-1 | image

* output_ports:

label | output_port_type
----|------
output2-1 | image

## WorkflowJob 3

![WorkflowJob 3](images/WorkflowJob3.jpg)

* job: segmentation
* settings: none
* input_ports:

label | input_port_type
----|------
input3-1 | image

* output_ports:

label | output_port_type
----|------
output3-1 | lute
output3-2 | voice

## WorkflowJob 4

![WorkflowJob 4](images/WorkflowJob4.jpg)

* job: classification_lute_tab
* settings: none
* input_ports:

label | input_port_type
----|------
input4-1 | lute
input4-2 | classifier

* output_ports:

label | output_port_type
----|------
output4-1 | classifier_result

## WorkflowJob 5

![WorkflowJob 5](images/WorkflowJob5.jpg)

* job: classification_voice
* settings: none
* input_ports:

label | input_port_type
----|------
input5-1 | voice
input5-2 | classifier

* output_ports:

label | output_port_type
----|------
output5-1 | classifier_result