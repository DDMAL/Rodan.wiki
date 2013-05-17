**NOTE: This is a temporary page detaling the requirements for the Salzinnes demo milestone of 2013-07-01.  It can be removed after that date.**

# Selected Pages

Just list the file names of the pages we should use here...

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
Next, we wish to identify each staff in the image and remove the lines from each.  For the identification, we can choose between two algorithms: Miyao or Dalitz.  Once one of the two algorithms is run, we manually do corrections to the regions.  (The documentation for both algorithms is on the Gamera project page.)

* **Job**: Miyao segmentation
 * **Task**: `gamera.toolkits.musicstaves.StaffFinder_miyao`
 * **Task**: NEED TO FILL THIS PART IN

* **Job**: Dalitz segmentation
 * **Task**: `gamera.toolkits.musicstaves.StaffFinder_dalitz`
 * **Task**: NEED TO FILL THIS PART IN

Once segmentation is accomplished, we remove the lines from each segment.

***

### 4 Neume classification


Shape classification.
Correction
* integrate Gamera classifier into Rodan [#17](https://github.com/DDMAL/Rodan/issues/17)

***

### 5 Pitch finding

Associates neumes with pitches.
Interactive job that corrects errors in pitch finding.

***


### 6 Packaging
MEI and image packaging