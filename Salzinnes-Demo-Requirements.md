**NOTE: This is a temporary page detaling the requirements for the Salzinnes demo milestone of 2013-07-01.  It can be removed after that date.**

# Selected Pages

# Processing steps

### 1 Greyscaling 
This is accomplished by a Gamera plugin or toolkit...not sure.  Need specifics

* `to_greyscale` Gamera plugin is probably the easiest way of converting from RGB -> Greyscale

### 2 Region of interest
Discerning those areas that contain music from all others.  Regions of interest are contained in 4-sided polygons.

* This can be done two ways: Automatic border detection (non-interactive job) or manual masking (interactive job).
** border_removal toolkit is in the [Document Preprocessing Toolkit](http://github.com/DDMAL/document-preprocessing-toolkit).

### 3 Binarization
Reduces image to black and white.

* Try `djvu_threshold` method. This works directly on RGB Images.
* The Brink algorithm and straight-up threshold algorithms are implemented in JS.

### 4 Segmentation
Further discerns lyrics from staves.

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