# Supported Software

We support a variety of image analysis software. We try to stick to open source solutions as often as we can, and we encourage our users to do the same.
Please click on a software to get a more detailed description 

**Open Source Software:**
* [FIJI](https://github.com/FrancisCrickInstitute/CALM/wiki/Supported-Software#fiji)  -- General Image Analysis Tool and Viewer. This is generally the first thing we recommend trying.
* [CellProfiler](https://github.com/FrancisCrickInstitute/CALM/wiki/Supported-Software#cellprofiler) -- Powerful pipeline analysis tool, great for making measurements of segmentable objects
* [Ilastik](https://github.com/FrancisCrickInstitute/CALM/wiki/Supported-Software#ilastik) -- 2D/3D pixel based machine learning classifier. Quickly train a model to differentiate between object/texture classes on a set of images
* [StarDist](https://github.com/FrancisCrickInstitute/CALM/wiki/Supported-Software#stardist) -- 2D/3D object based segmentation. Particularly useful for nuclei and other roundish objects
* CellPose -- 2D/3D object based segmentation. Particularly useful for cells and other oddly shaped objects
* [QuPath](https://github.com/FrancisCrickInstitute/CALM/wiki/Supported-Software#qupath) -- 2D segmentation for whole slide.
* [OMERO](https://github.com/FrancisCrickInstitute/CALM/wiki/Supported-Software#omero) -- image database system

**Commercial Software**
* Imaris -- 3D Image Viewer, capable of 3D image analysis and pixel based classifier similar to Ilastik. Floating licenses available to Crick Employees
* MATLAB -- Programming software suite with Image Analysis capabilities. License available for all Crick Employees. 

# Supported Languages
* Python -- Dave, Todd, Vanessa
* Java -- Dave
* Matlab -- Dave, Todd
* Fiji Scripting Language -- Dave, Todd, ChatGPT
* C - Greg Mashanov
* Fortran - Greg Mashanov

## Software installation
### FIJI

**[Download FIJI Here](https://fiji.sc/)**  
FIJI is a general purpose image analysis and scripting tool, that comes complete with many useful 'plugins'. In FIJI, a 'plugin' is simply an extension that adds functionality. 
***
FIJI can locally be installed on your computer simply by downloading and unzipping the file from [here](https://fiji.sc). 
1. Download FIJI
2. Move zip file to a folder where you want to install FIJI
3. Unzip FIJI
4. Look in the folder you unzipped FIJI in, there should be a folder called __Fiji.App__
5. In __Fiji.App__ there should be a program file ImageJ_*** that you double click to run FIJI

#### FIJI On The Cluster
FIJI can be run on the cluster. We recommend using FIJI on the OnDemand Desktop, and not using the FIJI app supplied by HPC. 
To download FIJI for use on HPC, follow [these directions](https://github.com/FrancisCrickInstitute/CALM/tree/master/Fiji)

***
### CellProfiler
You can download CellProfiler [here](https://cellprofiler.org/). There is extensive documentation on the CellProfiler website about how to use it. 
CellProfiler GUI is the best way to generate a pipeline to do your image analysis. We run frequent [CellProfiler classes](https://github.com/FrancisCrickInstitute/CALM/wiki/Courses#cellprofiler) on how to create a pipeline. For prototyping a pipeline it is generally sufficient to use a standard computer.  For medium to large scale image sets, we have CellProfiler installed on a few [Image analysis Workstations](https://github.com/FrancisCrickInstitute/CALM/wiki/Workstations).  Our VM_IM system is able to read/write directly to NEMO storage fairly quickly, and is a good computer for medium to large scale image sets.  

#### CellProfiler on HPC
#### For installing and running CellProfiler as an individual instance in your working directory on HPC/Nemo, please read the documentation [here](https://github.com/FrancisCrickInstitute/CALM/tree/master/CellProfiler).

We currently do support CellProfiler on the HPC cluster for running pipelines headless.  This is a good idea if you have a very large image set. For help running CellProfiler on the cluster, please contact Todd.
***
### Ilastik
You can download Ilastik [here](https://www.ilastik.org/). Ilastik is a pixel based classifier, that works in both 2D and 3D. It is very powerful at segmentation by color, intensity, texture and other pixel based parameters. To use it, you "simply" paint with your mouse cursor the background of your image, as well as representative regions that you are trying to segment. This is done iteratively to create a good pixel classifier that can be run on many images, either through Ilastik or imported into your FIJI or CellProfiler pipelines.  We support Ilastik on some of our [Image Analysis Workstations](https://github.com/FrancisCrickInstitute/CALM/wiki/Workstations) and on the Nemo Compute Cluster (HPC). 

#### For directions on how to use Ilastik on the HPC cluster, please read [here](https://github.com/FrancisCrickInstitute/CALM/tree/master/Ilastik)

***

### QuPath
You can download QuPath [here](https://qupath.github.io/).

#### Installing QuPath on your Personal Computer
You will need to download and unzip the file on your computer.
Please follow the directions for Mac and Windows [here](https://qupath.readthedocs.io/en/stable/docs/intro/installation.html#installation)

#### Installing QuPath in your working directory 
* Download QuPath for Linux and put it in your working directory on nemo. It will have a file extension of .tar.xz
* Open up an OnDemand GPU Desktop. For instructions on how to do this, see [this documentation](https://wiki.thecrick.org/display/HPC/Analysis+%7C+Simulation+%7C+Processing).
* Open up a terminal in OnDemand (right click anywhere on the screen and open up xterm)
* Navigate to the folder on Nemo in which you put the QuPath installation file (this is __/path/to/QuPath__)
* use the command __tar -xf QuPath-******.tar.xz__ Where the ***** represents the version of QuPath
* use the command __chomd u+x /path/to/QuPath/bin/QuPath__ to change the permissions of the launcher
* Navigate to the folder /path/to/QuPath/bin/ and type in __./QuPath__ to run QuPath



***
### StarDist
[StarDist](https://pypi.org/project/stardist/) is a python library and machine learning model used primarily to identify nuclei.
***
### CellPose

***
### Omero
  - [Crick's OMERO Guide](https://franciscrickinstitute.github.io/crick-omeroguide/)
  - Contact [kenneth.ho\@crick.ac.uk](mailto:kenneth.ho@crick.ac.uk?subject=OEMRO_newuser_request) to register 
***