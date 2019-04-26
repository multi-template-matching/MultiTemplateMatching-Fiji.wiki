## In Fiji
- Activate the __IJ-OpenCV__ update site and the __Multi-Template Matching__ update site (`Help>Update...>Manage update sites`)
- The Plugins will be available in `Plugins>Multi-Template Matching`  

Alternatively a pre-configured zipped Fiji installation is archived on Zenodo.  
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.2650856.svg)](https://doi.org/10.5281/zenodo.2650856)  
Just unzip the file and launch the .exe file.

__NB:__
- `cp0 character encoding exception` -> It does not prevent the execution of the plugins but see section [[Issues|Issues]] to fix it.
- The plugins do not work with ImageJ 1.52n due to a bug in ImageJ (fixed in ImageJ 1.52o)

## In Knime
Install the following extensions in Knime : 
- `Knime image processing`   
- `Knime image processing - Python extension`    
- `Knime python integration`  

Set up a new pre-configured python environment in Anaconda using the dependency file (see the code tab).  
To do so, once anaconda installed, open the anaconda prompt in the folder containing the environment file and type  
`conda env create -f environment.yml`    

Then set the python environment in KNIME  
_File>Preferences>KNIME>Python_  
and paste the path to the `python.exe` usually in `C:\SomePath\Anaconda\envs\KNIME-TemplateMatching`

Finally download and open the workflow file [Multi-Template matching](https://github.com/acquifer/RoiDetection/blob/master/KNIME/MultiTemplate-NMS/MultiTemplateMatching-NMS.knwf)

Alternatively a pre-configured KNIME installation and Anaconda environment are archived on Zenodo.   
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.2650851.svg)](https://doi.org/10.5281/zenodo.2650851)  
Just unzip the KNIME.zip to have a functional KNIME installation. It is still needed to set the python environment in KNIME.  

Similarly unzip the archived environment in a new subfolder of `C:\SomePath\Anaconda\envs\`.