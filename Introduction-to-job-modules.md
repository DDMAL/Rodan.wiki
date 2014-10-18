Jobs are modules that do a specific task in a workflow. This can be as simple as converting an image into a greyscale representation, or as complex as performing shape analysis and recognition on an image. This section will serve as an introduction on how to write Jobs for Rodan so that they can be used in a workflow.

# Code structure

All job code should be contained in the rodan/jobs directory. There are several sub-directories of job packages, like `gamera`, `neon`, etc. If we wanted to integrate new toolkit, for example Aruspix, we would create an `aruspix` module, and store the code for aruspix jobs in this module.

Since each package will likely need its own method of running its code, each package should be self-contained, containing all the code necessary to load and run the functions of that package.

In the `rodan/jobs/__init__.py` file you will find the loading mechanism for importing jobs into Rodan. Each import statement is wrapped in a `try: except ImportError:` block, which allows Rodan to start up even if the job modules are not installed.

`rodan/jobs/master_task.py` contains the code of Rodan master task. You can find more information about master task in [workflow execution](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---WorkflowRun-Execution). There is also a base task called `RodanTask` in `rodan/jobs/base.py`, which should be inherited by all Celery tasks of Rodan jobs.


# Define a Job

Every job or job package should define two Python modules: `module_loader.py` and `celery_task.py`. In `module_loader.py`, a loader function should be defined to load `Job`, `InputPortType` and `OutputPortType` into Rodan database. 

Following fields of a `Job` object should be defined:
* `job_name`: name of the corresponding Celery task.
* `author`: give information about who was responsible for writing the job.
* `description`: give documentation about the job.
* `category`: used to group and organize the jobs (e.g., in the Gamera interface).
* `enabled`: boolean field.
* `interactive`: boolean field, denoting whether the Job needs user input.
* `settings`: an array of user-modifiable job settings. Typically this is something like:

```
    [{
        default: "-1.0",          The default value of the setting. Also used as the runtime value.
        has_default: true,        Whether this has a default value or not. Settings that accept numeric arguments usually have a default.
        name: "noise_variance",   The setting's name. Used both for display, as well as the keyword argument.
        type: "real"              The value type. Could be "real" or "int", etc...
    }, ...]
```

For `InputPortType` and `OutputPortType`, following fields need to be defined:

* `job`: a foreign key to the Job.
* `name`: used to differentiate different types of ports.
* `resource_types`:  an array of file types that are accepted by a given job (for `InputPortType`) or that can be produced by a given job (for `OutputPortType`).
* `minimum` and `maximum`: restriction of number of this type of port.


As well, when a job gets loaded into Rodan, it also gets registered as an available Celery task defined in `celery_task.py`. Celery tasks are defined as a class inherited from base class `RodanTask`, which is a subclass of Celery `Task`. Here are the attributes and methods that should be defined or implemented:

* `name`: should be same as the name field of `Job`.
* `run_my_task(self, inputs, settings, outputs)`: the code that gets executed in Celery. This method should only take care of file operations. `inputs` and `outputs` are Python dictionaries of the name of `Input/OutputPortType` to a list of dictionaries as `{'resource_types': ['png', 'image'], 'resource_path': '/some/path.ext'}`. `settings` is a Python dictionary of actual RunJob settings taken from database. Note that database operations are strictly forbidden in this method.
* `error_information(self, exc, traceback)`: this method should a dictionary of `{'error_summary': '...', 'error_details': '...'}` to provide user-friendly messages.


Let's look at a more concrete example.

## Gamera Jobs

In `rodan/jobs/gamera/`, the module `module_loader.py` defines a single method, `create_jobs_from_module` which handles the conversion of Gamera jobs into something that can be used in Rodan.

A Gamera Job is registered as the fully namespaced Gamera module name, e.g., `gamera.plugins.threshold.bernsen_threshold` or something along those lines.

When loading a job, your module should define a `load_module()` method that does the work of preparing the Job for Rodan. For example, the image transformation module defines the following:

```python
from rodan.jobs.gamera.module_loader import create_jobs_from_module
from gamera.plugins import image_conversion


def load_module():
    create_jobs_from_module(image_conversion)
```

In this instance, the `create_jobs_from_module` method is called to introspect the `image_conversion` Gamera plugin and load it into the Jobs table, as well as registering it as a task that can be run in Celery.