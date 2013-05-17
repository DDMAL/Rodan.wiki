**NOTE: This is a temporary page detaling the requirements for the Salzinnes demo milestone of 2013-07-01.  It can be removed after that date.**

# Video

We made an [un-cut video](https://dl.dropboxusercontent.com/u/1996023/rodan-demo-uncut.mov) of a demo of the first version of Rodan. I will put references to timepoints in the video below. -- AH

# Selected Pages

Just list the file names of the pages we should use here...

# Workflow
These are the abstract "steps" that each workflow will execute.  Each step is made up of "jobs" that represent a Rodan **Job**.  The individual jobs require the execution of one or more tasks, each of which has its functionality defined from a toolkit, plugin etc.

### 1 Determining region of interest 
This step discerns the ornamental and superfluous elements of the image (e.g. illuminations) from the area(s) that contain the actual music.  

* **Job**: greyscaling - convert the original RGB image to a greyscale; this is required for region masking
 * **Task**: `gamera.plugin.image_conversion.to_greyscale`
  * input: `image (original)`
  * output: `image (greyscaled)`

Once greyscaling is done, the workflow may use one of two jobs.

* **Job**: automated region masking
 * **Task**: `border_removal` toolkit is in the [Document Preprocessing Toolkit](http://github.com/DDMAL/document-preprocessing-toolkit)
   * input: `image (greyscaled)`
   * output: `image (mask)`
 * **Task**: `gamera.ImageBase.mask`
   * input: `image (original)`, `image (mask)`
   * output: `image (original masked)`

* **Job**: manual region masking †
 * **Task**: NEED TO FILL THIS PART IN
   * input: ???
   * output: ???
 * **Task**: `gamera.ImageBase.mask`
   * input: `image (original)`, `image (mask)`
   * output: `image (original masked)`

†: The manual mask task can be done with the Python Image Library (PIL). We can also use the Interactive "Crop" interface for determining the mask area. Briefly: Create an all-white mask image the size of the input image; use the rectangle returned by the "crop" interactive job to create a black area on the mask image; apply the mask to the original.

You will need to check the documentation for PIL, but I believe this can be performed on a full RGB image.

See video @ 3:44. This is a crop; I think we can do a mask to maintain the original image size.

***


### 2 Binarization
This step changes the RGB image to black and white ("ONEBIT").  There are two suggested methods of binarization.

* **Job**: djvu threshold
 * **Task**: `gamera.plugin.threshold.djvu_threshold` - this works directly on RGB
   * input: `image (original masked)`
   * output: `image (original b&w)`

* **Job**: Brink threshold
 * **Task**: `gamera.plugins.threshold.threshold` - **NOTE: Anton is working on incorporating this (I think)**
   * input: `image (original masked)`
   * output: `image (original b&w)`

†: Anton is working on incorporating the existing JavaScript interface into the Rodan client. However, since Brink is simply a threshold estimation algorithm, we can just use the Gamera `threshold` module to perform the actual task.

See video @ 4:30 for an example of our JavaScript threshold interface. 

One further task that has given us better results is the `despeckle` task. This can be run with a static value of `100` for the despeckle_value.

See: [`old_code/old_jobs/morphology.py`](https://github.com/DDMAL/Rodan/blob/master/old_code/old_jobs/morphology.py#L10) for an implementation of the non-interactive despeckle interface.

***

### 3 Segmentation

**NB: You can see, for reference, the staff detection process in [`old_code/old_jobs/staff_finding.py`](https://github.com/DDMAL/Rodan/blob/master/old_code/old_jobs/staff_finding.py).**

Segmentation is the process of separating out the areas of music from the other page elements (illuminations, text, etc.). This primarily involves **staff detection**. The interactive portion of this job uses a mask correction interface. You should view the video @ ~7:13 for how this process occurs.

First we perform *Staff Detection* to try and figure out where the staves are. We've found that the MusicStaves toolkit's `miyao` staff detection algorithm works best. The output of staff detection is a list of polygonal points that represent areas on the page where the staff detection things there are staff lines.

We then present this as highlighted areas on the image to the user in an interactive task. The user edits the points, correcting any mis-recognized staff areas. They then submit a new list of points back to the server.

The job will then take these points and mask out these areas on an image so that we're just left with staff lines areas for the next task.

This may be a compound task that, unfortunately, involves a possible rotate task. Thankfully, I think the rotate will be minimal at best, so it shouldn't throw our page co-ordinates off too much. (We need to correct for rotation first, since the line tracking in Miyao works best if we have non-rotated lines).

We have an automatic rotation correction module available in the document preprocessing toolkit.

We have also found that performing a rank filter on the image just before doing staffline detection also helps the staffline detection since it dilates the lines and makes them easier to track.

In order, here are the jobs that we should use:

* **Job:** Automatic rotation correction
  * [`gamera.toolkits.lyric_extraction.plugins.border_lyric.correct_rotation`](https://github.com/DDMAL/document-preprocessing-toolkit/blob/master/lyric-extraction/gamera/toolkits/lyric_extraction/plugins/border_lyric.py#L38). This will correct rotations up to 8° from straight.
* **Job:** Rank Filter
  * [`image_instance.rank(9,9,0)`]. This will dilate the image and make it easier for staffline detection. We've used the parameters given previously. (If we're really ambitious we can make this a user-configurable bit to this job, but that's low priority at this point.)
* **Job:** Miyao Staff Finding
  * [`gamera.toolkits.musicstaves.stafffinder_miyao`]. Pass in the rank-filtered image and 0, 0 as the arguments.

The Miyao Staff Finder will output a list of poly points. This should be passed back to the user for confirmation and correction in an interactive job. Once the corrected poly points are returned, we perform one further task:

* **Job:** Image Masking
  * Python Image Library. See [`old_code/old_jobs/segmentation.py`](https://github.com/DDMAL/Rodan/blob/master/old_code/old_jobs/segmentation.py#L9) for the exact process.

The output of the Segmentation task should be an image that has masked out all page elements except the music staves.

***

### 4 Staff removal

The Staff Removal process prepares the glyphs on the image for classification by removing the lines that connect the neume glyphs. We have found that the Roach & Tatem staff line removal job in Gamera works best for this task.

This task returns an image with the stafflines removed. All that should be on the image are the neume & clef glyphs.

* **Job**: Roach & Tatem Staffline Removal
 * **Task**: `gamera.toolkits.musicstaves.musicstaves_rl_roach_tatem`
   * input: `image (original b&w)`
   * output: `image (original b&w staves)`
 * **Task**: NEED TO FILL THIS PART IN
   * input: ???
   * output: ???
 * **Task**: `gamera.ImageBase.mask`
   * input: 
   * output: 

***

### 5 Neume classification
At this point we have a collection of shapes that can be classified as neumes.  We attempt automated classification, then manual correction.  (Note: a number of manual runs will have to be done to build a library for the automated algorithm.)

We need to perform a connected component analysis on the image to break the image into glyphs. Gamera has the `.cc_analysis()` method. See: [`old_code/old_jobs/classification.py`](https://github.com/DDMAL/Rodan/blob/master/old_code/old_jobs/classification.py) for the exact process.

* **Job**: automated neume classification
 * **Task**: Gamera `kNNNonInteractive` - [kNN non-interactive classifier](http://gamera.sourceforge.net/doc/html/classify.html#k-nearest-neighbor-classifier)
   * input: 
   * output: 

* **Job**: manual neume classification
 * **Task**: integrate Gamera classifier into Rodan [#17](https://github.com/DDMAL/Rodan/issues/17)
   * input: 
   * output: 

***

### 6 Pitch finding
The neumes have been classified, so now they have to be reapplied to the staves.  We first attempt by automation, then manual correction.

See: [`old_code/old_jobs/pitch_finding.py`](https://github.com/DDMAL/Rodan/blob/master/old_code/old_jobs/classification.py) for the process here.

* **Job**: automated pitch finding
 * **Task**: `AomrObject.pitch_finding` - currently exists as an old job in old Rodan. See the previously linked file in `old_code/old_jobs/pitch_finding.py`
   * input: Image
   * output: Image + MEI file

This also requires [`libmei`](http://github.com/DDMAL/libmei), a C++ library for reading/writing MEI with Python bindings. (Neon requires libmei as well).

***

### 7 Interactive Pitch Correction

We use the Neon interface for manual pitch correction. Neon takes an image file and an MEI file. It will present the user with an interface for correction. See the video @ ~10:45 for how this works.

The code for doing this in the old version of Rodan is in [`old_code/old_jobs/neon.py`](https://github.com/DDMAL/Rodan/blob/master/old_code/old_jobs/neon.py). Neon can be run as a standalone application, so it has some additional code that needs to be integrated.

This can probably be integrated by creating a `rodan/jobs/neon/` folder and packaging all Neon-related code in there. We can then create a `urls.py`, `views.py`, etc. in the neon jobs folder, and then import in the Rodan application as necessary.

***

### 8 Packaging
At this point we are left with a MEI file.  This should be packaged with the original image. For now, we can present the user with a way of downloading the file.

* **Job**: packaging
 * **Task**: zip the original image and MEI file
   * input: `MEI`, `image (original)`
   * output: `zip`
***

### 9 Indexing

We have an existing MEI indexing script that can take an MEI file and index the pitch n-grams and their locations in a Solr database. See: `old_code/old_jobs/solr_resources/MEI2Solr.py`.