Jobs are modules that do a specific task in a workflow. This can be as simple as converting an arbitrary image into PNG format, or as complex as performing shape analysis and recognition on an image. This section will serve as an introduction on how to write Jobs for Rodan so that they can be used in a workflow.

# Code structure

All job code should be contained in the rodan/jobs directory. There are several sub-directories of job packages, like `gamera`, `neon`, etc, considered of different "vendors". If we wanted to integrate new toolkit, for example Aruspix, we would create an `aruspix` package, and store the code for aruspix jobs in this package.

Since each package will likely need its own method of running its code, each package should be self-contained, containing all the code necessary to load and run the functions of that package.

In the `rodan/jobs/load.py` file you will find the loading mechanism for importing jobs into Rodan. This file only imports the top module of each package. Therefore, job vendors should import their own codes in `__init__.py` in their own packages. Vendors' import statement should be wrapped in a `try: except ImportError:` block, which allows Rodan to start up even if the job requirements are not installed, or use `rodan.jobs.module_loader(module_name_string, callback_func)` function which automatically wraps the import statement in a `try...except` block.

# Define a Job

To define a job, the first step is to inherit base class `RodanAutomaticTask` or `RodanManualTask` in `rodan/jobs/base.py`. Following attributes should be defined in the inherited class:

* `name`: a string. Name of the corresponding Celery task.
* `author`: a string. Name of the author.
* `description`: a string. Give documentation about the job.
* `category`: a string. Used to group and organize the jobs (e.g., in the Gamera interface).
* `enabled`: a boolean.
* `settings`: a list/tuple of descriptions of job settings. Typically like:

```
    [{
        default: "-1.0",          The default value of the setting. Also used as the runtime value.
        has_default: true,        Whether this has a default value or not. Settings that accept numeric arguments usually have a default.
        name: "noise_variance",   The setting's name. Used both for display, as well as the keyword argument.
        type: "real"              The value type. Could be "real" or "int", etc...
    }, ...]
```

* `input_port_types` and `output_port_types`: a list/tuple of descriptions of port types. The description is a dictionary with following keys:
    * `name`: a string. Used to differentiate different types of ports.
    * `minimum` and `maximum`: an integer. Restriction of number of this type of port.
    * `resource_types`:  a list of MIME-type strings, or a filter function (string -> boolean). Represents the MIME-types that are accepted by this type of input port, or that can be produced by this type of output port. Examples are `['image/rgb+png', 'image/greyscale+png']` and `lambda mime: mime.startswith('image/')`.

These attributes serve as definitions of the job. Inheriting the base class `RodanAutomaticTask` or `RodanManualTask` will automatically trigger the database initialization process, where `Job`, `InputPortType` and `OutputPortType` instances are created in the database according to these attributes.

In the inherited class of `RodanAutomaticTask`, following methods should be implemented that will be called in run time:

* `run_my_task(self, inputs, settings, outputs)`: the code that gets executed in Celery. This method should only take care of file operations. `inputs` and `outputs` are Python dictionaries of the name of `Input/OutputPortType` to a list of dictionaries, for example `{'resource_type': 'image/rgb+png', 'resource_path': '/some/path/to/file'}`. `settings` is a Python dictionary of actual RunJob settings that user has provided. Database operations are strictly forbidden in this method. Return value of this method is the final return value of the Celery task. This method can raise any exceptions.
* `my_error_information(self, exc, traceback)`: this method should return a dictionary of `{'error_summary': '...', 'error_details': '...'}` to provide user-friendly messages.
* `test_my_task(self, testcase)`: the code that tests the functionality of the task. `testcase` will have `assert*` methods and a `new_available_path()` method that returns an available path (in the temporary folder that will be automatically deleted after test). The `test_my_task` method should create the `inputs` and `outputs` dictionaries and pass them by calling `run_my_task(inputs, settings, outputs)` method, together with creating the test input files.

In the inherited class of `RodanManualTask`, following methods should be implemented that will be called in run time:

* `get_my_interface(self, inputs, settings)`: should return a tuple of `(template, context)` where `template` is a Django `Template` object and `context` is a dictionary. The Interactive view will call this function and render the HTML page according to the return value.
* `save_my_user_input(self, inputs, settings, outputs, user_input)`: validate the user input and save it as the outputs. It can raise `rodan.jobs.base.ManualJobException` with an error message that will cause a 400 HTTP response to the user (rejecting user's input).

Let's look at a more concrete example.

## Automatic: `rodan.jobs.conversion.to_png`

This job converts arbitrary image to PNG format. In `rodan/jobs/conversion/to_png.py`, there defines a class named `to_png` inherited from base class `RodanTask`. From the attributes of this class, we can tell that it accepts a single input of any image type, and produces a single output of type `image/rgb+png`.

In method `run_my_task`, it first retrieves the path of input file and output file, then opens the input file, and finally saves the result into output file.

In method `test_my_task`, it constructs `inputs` and `outputs` dictionaries, with `resource_path`s being the available paths that have not had files yet. Then it calls `PIL.Image.new()` to create an input image file at the `resource_path` of `inputs`, runs its task, and asserts that the format of output image is PNG.

This Python module is imported by `rodan/jobs/conversion/__init__.py`, which is imported by `rodan/jobs/load.py`. When Celery starts, it finds `rodan/jobs/load.py` (as indicated in `rodan.settings.CELERY_IMPORTS`), which eventually imports the module containing the class `to_png`. At the same time the class `to_png` is defined, the corresponding Celery task is registered in Celery registry, and `Job`, `InputPortType` and `OutputPortType` instances are automatically created in Rodan database if they do not exist. The automatic process is implemented by utilizing Python's metaclass mechanism, which could be found at `rodan/jobs/base.py`.

## Interactive: `rodan.jobs.gamera.interactive_tasks.rdn_rotate`

This interactive task consists of two parts: ManualRotateTask and ApplyRotateTask. The manual task takes an input image, and outputs a text file containing angle. The automatic task takes both the same input image and the text file containing the angle, and outputs the rotated image.

In method `get_my_interface` of manual task, the template file `gamera/interfaces/rdn_rotate.html` is loaded and returned. The `rodan/jobs/` directory is extended to be a folder where Django finds templates. Inside the template file, custom JavaScripts are loaded using Django's `include` template tag (this may be replaced with a custom `raw_include` tag that does not parse JavaScript code using Django's template language).

In method `save_my_user_input`, `userdata` is checked to have the parameter of `angle`. If it passes validation, the value of angle will be stored into the output text file.

