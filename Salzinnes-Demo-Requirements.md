**NOTE: This is a temporary page detaling the requirements for the Salzinnes demo milestone of 2013-07-01.  It can be removed after that date.**

# Selected Pages

# Workflow
These are the abstract "steps" that each workflow will execute.  Each step is made up of "jobs" (that represent a Rodan **Job**.  The individual jobs require the execution of one or more tasks, each of which has its functionality defined from a toolkit, plugin etc.

### 1 Determining region of interest 
This step discerns the ornamental and superfluous elements of the image (e.g. illuminations) from the area(s) that contain the actual music.  

* **Job**: greyscaling - convert the original RGB image to a greyscale; this is required for region masking
 * **Task**: Gamera plugin `to_greyscale`

Once greyscaling is done, the workflow may use one of two jobs.

* **Job**: automated region masking
 * **Task**: `border_removal` toolkit is in the [Document Preprocessing Toolkit](http://github.com/DDMAL/document-preprocessing-toolkit)
 * **Task**: `ImageBase.mask` method is dynamically added to the `ImageBase` class upon initialization.  The mask used should be the result of `border_removal`.

* **Job**: manual region masking
 * **Task**: NEED TO FILL THIS PART IN
 * **Task**: `ImageBase.mask` method is dynamically added to the `ImageBase` class upon initialization.  The mask used should be the result of `border_removal`.


***


### 2 Binarization
This step changes the RGB image to black and white.  There are two suggested methods of binarization.

* **Job**: djvu threshold
 * **Task**: Gamera plugin `djvu_threshold` - this works directly on RGB

* **Job**: Brink threshold
 * **Task**: Gamera plugin `brink_threshold` - **NOTE: Anton is working on incorporating this (I think)**


***


### 3 Staff removal
Next, we wish to identify each staff in the image and remove the lines from each.

* **Job**: segmentation

NOT DONE EDITING - NEED TO PICK UP FROM HERE!!!

### 5 Reverse mask
Lyric-area segment inverses are used as masks to get only the staves.

### 6 Staff removal
Remove staff lines.

### 7 Recognition
Shape classification.

### 8 Correction
Interactive job that corrects errors from recognition.
##### Requirements
* integrate Gamera classifier into Rodan [#17](https://github.com/DDMAL/Rodan/issues/17)

### 9 Pitch finding
Associates neumes with pitches.

### 10 Correction
Interactive job that corrects errors in pitch finding.

### 11 MEI and image packaging