**This page contains instructions on how to install SPT-DataLab and will be updated as the project naturally evolves.**

To cite this work, please use:

> José Duarte, Bruno Silva, José Moreira, Paulo Dias, Enrico Miranda, and Rogério L. C. Costa. 2019. **Towards a qualitative analysis of interpolation methods for deformable moving regions**. In *Proceedings of the 27th ACM SIGSPATIAL International Conference on Advances in Geographic Information Systems (SIGSPATIAL '19)*. ACM, New York, NY, USA, 592-595. DOI: https://doi.org/10.1145/3347146.3359368 

## SPT-DataLab set up instructions.
This application can only be executed on a Windows Operative System (Windows 10 recommended) and both java 8 and maven (3.5 or higher) must be installed.

SPT-DataLab Jar files for defined releases are available at https://github.com/most-ieeta/SPT-DataLab/releases

You can also download SPT-DataLab source code and install the base application, simply by running a clean and build in the maven project:
`mvn clean install`

## Region Interpolation Methods installation and configuration.
This application contains different interpolation methods from different external libraries. To use them, additional configurations must be performed. You can use the application without doing the following steps, but certain interpolations methods will be unavailable. If you are only interested in one interpolation method, follow the steps for that specific method.

### SPTMesh
SPTMesh requires a 32 bit JDK to be executed within the SPT-DataLab app. To do this:
 - If running the project using the **.jar** of the project, use `<path_to_jdk_or_jre>\bin\java.exe -jar SPTDataLab.jar`, or use a 32 bit jdk as default in your OS.
 -  if using **NetBeans**, right click on the **app project -> properties -> compile -> on java platform drop-down**, select the path to a **32 bit JDK installation**.

**Note:**

Currently, SPTMesh can only run on a Windows OS and was built with VS 2017. You must have the C++ Redistributable for Visual Studio installed. This includes the redistributables for version (**to be safe**): 2008, 2010, 2015, 2017 X86.
You must place the contents of directory "SPTDataLab_libraries" on the SPTDataLab Project directory on the following directory of the 32-bit jdk: 
<path to jdk>\lib.

### PySpatioTemporalGeom Library
To install and use PySpatioTemporalGeom:

1. Install `Python 2.7` and `pip` in your system https://www.python.org/.
2. Install PySpatioTemporalGeom with: `pip install pyspatiotemporalgeom`.

**Note:**
This method may not install the most recent version (at least, at the time of writing this document). If this is the case, a manual installation can also be performed. Download PySpatioTemporalGeom source code and locate the python 2.7 installation folder on your system. Place the source code in **Lib\site-packages** inside your python 2.7 installation folder.

3. Install the geomet library with: `pip install geomet`

* Documentation: https://pypi.org/project/pyspatiotemporalgeom/.
* Source code: https://bitbucket.org/marmcke/pyspatiotemporalgeom/downloads/.

### Secondo
Secondo is available at http://dna.fernuni-hagen.de/secondo/. It can be installed from source, but a virtual machine can also be downloaded and used. In both cases, you may need to install the **RegionInterpolation2 algebra**.

1. Start the secondo server:
* `cd secondo/bin`
* `./SecondoMonitor -s`

2. Start the java gui:
* `cd secondo/Javagui`
* `./sgui`

3. Execute the command: `list algebras` and check if you can find **RegionInterpolation2Algebra** in its output. If you cannot find it then you need to install it.

###  Installing the **RegionInterpolation2Algebra**.
* `cd /home/secondo/secondo`
* Open the **makefile.algebras** file.
* Add this to the file and save it:
* `ALGEBRA_DIRS += RegionInterpolation2`
* `ALGEBRAS     += RegionInterpolation2Algebra`
* E.g. after:
* `ALGEBRA_DIRS += MovingRegion`
* `ALGEBRAS     += MovingRegionAlgebra`

* Build secondo with (**stop the server first if it is running**):
* `cd secondo`
* `make`

* **Check step 2 again.**

### Connecting to Secondo via SPT Data Lab.

1. Supply a configuration file with the name **secondo_config.txt** with the following information and structure:

`host=<secondo_server_host>`

`port=<secondo_server_port_number>`

`database_name=<name_of_the_database_to_be_used>`

`object_name=<name_of_the_object_to_query, example: moving_region>`

2. Create a database on the server to be used, e.g. `create database test;`

### Using Secondo from SPT Data Lab.

1. Start the secondo server:
* `cd secondo/bin`
* `./SecondoMonitor -s`

2. Start the optimiser server:
* `cd secondo/Optimizer`
* `./StartOptServer`

**If everything worked as expected, now you can connect to Secondo from SPT Data Lab.**

**Note:**

Currently, it is expected that **secondo_config.txt** is located in the same directory from where the project is running:
* If running from the .jar, this file must be in the same directory as the .jar.
* If running using an IDE, this file must be located in the root directory of the project.

## Integration with external tools for the preprocessing pipeline.

In its second version, SPT Data Lab integrates a set of external tools for segmentation and geometry matching, as described [here](https://github.com/most-ieeta/SPT-DataLab/wiki/SPT-DataLab---GUI-Application#integration-with-external-tools). 

The source and binaries of the segmentation tools (e.g. segmenter, auto_segmenter, hsv, frame_extractor, auto_segmenter, draw_wkt and simplifier) are available in the [preprocessing_extraction repository](https://github.com/most-ieeta/preprocessing_extraction). To run such tools from SPT Data Lab, you have to install them as in described in their repository. Then, create a file named *default_directory.txt* in the same path of SPT Data Lab jar file. In the *default_directory.txt* you must add the full path to the folder that stores the binaries of the segmentation tools.

The code of geometry matching algorithm is available in the [geometry_matching repository](https://github.com/most-ieeta/geometry_matching). You should create a subfolder named *aco* of the default folder you included in the *default_directory.txt* file. Then all the files of the *spt datalab version* of the geometry_matching repository on such *aco* folder. Also, as the integration is through MATLAB engine, you must have the *MATLAB Engine API for Java* installed.