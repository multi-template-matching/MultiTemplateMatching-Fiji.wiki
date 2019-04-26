<img src="https://github.com/LauLauThom/MultiTemplateMatching/blob/master/Images/Screen_MatchListImage.JPG" alt="Form" width="600" height="450">

For this plugin, a list of templates and a list of images (single plane, not stacks) can be provided as input files (i.e. they do not need to be open before the macro is run).  
For each image, each template will be searched and the best match among them will be returned.

__NOTE:__ 
- If _Open Images_ is ticked, the images in the list must have the same dimensions and will be opened as a stack
- This plugin is __not macro-recordable__ (the list file input is not yet compatible).

## Search region
__An optional rectangular search region can also be provided as a *.roi file__ to limit the search to a fraction of the images.  

ROIs can be saved from the RoiManager : 
* Open one of the images of the image series
* Draw the search region as a rectangular ROI and add it to the RoiManager (Press t) 
* Save it locally as a roi file. (RoiManager>More>Save...). See wiki section [[Save and Open regions of interest|Save and Open regions of interest]]