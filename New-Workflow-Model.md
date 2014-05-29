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

An `input_port` is just a duple that has two things:
* resource type
* name/id (unique to the particular `Job.input_ports` to which it is associated)

The name/id is obvious.  The resource type must be one of a pre-defined list that is defined in the workflow system.  For example, this list could include:

* XML
* image file types
* audio file types

Note that the resource type is merely a label as the workflow system sees it.  That is, an `input_port` doesn't know what an XML file IS; rather, it knows that it needs to intake a resource that is of type XML.

Since we have resource types, we must have resources!  

## Workflow Execution


## Celery