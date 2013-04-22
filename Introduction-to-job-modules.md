Jobs are modules that do a specific task in a workflow. This can be as simple as converting an image into a greyscale representation, or as complex as performing shape analysis and recognition on an image. This section will serve as an introduction on how to write Jobs for Rodan so that they can be used in a workflow.

# Code structure

All job code should be contained in the rodan/jobs directory. At present there is just one sub-directory, `gamera`, but newer job packages should have their own separate module here. For example, if we wanted to integrate Aruspix, we would create an "aruspix" module, and store the code for aruspix jobs in this module.

Since each package will likely need its own method of running its code, each package should be self-contained, containing all the code necessary to load and run the functions of that package.

In the `rodan/jobs/__init__.py` file you will find the loading mechanism for importing jobs into Rodan. Each import statement is wrapped in a `try: except ImportError:` block, which allows Rodan to start up even if the job modules are not installed.

Let's look at a more concrete example.

## Gamera Jobs

In `rodan/jobs/gamera/` there are three 'helper' modules: `module_loader.py`, `argconvert.py` and `celery_task.py`. The Module Loader defines a single method, `create_jobs_from_module` which handles the conversion of Gamera jobs into something that can be used in Rodan.

This method uses some introspection about a Gamera module to define a Job that then gets loaded into Rodan. The important bits of any job are:

* `input_types`: The file (pixel) input types that are accepted by a given job; (See the Gamera pixel types in the `settings.py` file for their definition)
* `output_types`: The file (pixel) output types that are produced by a given job;
* `settings`: An array of user-modifiable job settings. Typically this is something like:

```
    {
        default: "-1.0",          The default value of the setting. Also used as the runtime value.
        has_default: true,        Whether this has a default value or not. Settings that accept numeric arguments usually have a default.
        name: "noise_variance",   The setting's name. Used both for display, as well as the keyword argument.
        type: "real"              The value type. Could be "real" or "int", etc...
    }
```

As well, when a Gamera module gets "parsed" for loading into Rodan, it also gets registered as an available celery task. This is registered as the fully namespaced Gamera module name, e.g., `gamera.plugins.threshold.bernsen_threshold` or something along those lines.

Additionally, a job must define its Category, which is used to group and organize the jobs in the Gamera interface. Optionally, a `description` field may give documentation about the job, and an `author` can give information about who was responsible for writing the job.

When loading a job, your module should define a `load_module()` method that does the work of preparing the Job for Rodan. For example, the image transformation module defines the following:

```python
from rodan.jobs.gamera.module_loader import create_jobs_from_module
from gamera.plugins import image_conversion


def load_module():
    create_jobs_from_module(image_conversion)
```

In this instance, the `create_jobs_from_module` method is called to introspect the `image_conversion` Gamera plugin and load it into the Jobs table, as well as registering it as a task that can be run in Celery.

## Gamera Celery Tasks

Next, let's have a look at the `rodan/gamera/celery_task.py` file. In it, we define one class, `GameraTask`, which contains the code necessary for running Gamera modules as a celery task. It subclasses the Celery `Task` class, and contains two methods, `run` and `on_success`.

When we "run" a workflow, we're essentially chaining a number of image processing modules together, with each taking the output of the previous job. When a workflow run is initiated, we create a sequence of `RunJob` instances, which represents a Job that is part of a workflow run.

The first thing the GameraTask `run` method does is retrieve the RunJob instance. It then checks it to see if it's an interactive job and requires input. If it does, it puts it back in the Celery queue for future processing. If not, it will produce an image result which is saved to the database and to the filesystem.

After a successful run, it will then create an image thumbnail for the result image so that we can view the result in a browser. This happens in the `on_success` handler.

# Defining New Jobs

Implementing new types of image processing can be quite easy, provided you follow the "protocol" established by the Job system for retrieving input, providing output, and passing in settings. The implementation of these may vary depending on the type of processing you are doing, but so long as you follow the structure of a job.
