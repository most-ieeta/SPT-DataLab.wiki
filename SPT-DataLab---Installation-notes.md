**This page contains instructions on how to install SPT-DataLab and will be updated as the project naturally evolves.**

## SPT-DataLab set up instructions.
This application can only be executed on a Windows Operative System (Windows 10 recommended) and both java 8 (32 bit) and maven (3.5 or higher) must be installed.

- **IMPORTANT**! The Maven project SPT_DataLab contains various modules, including the app module, which contains the UI and the region interpolation methods to run via the command line. It must be compiled with:
`mvn clean:clean resources:resources compiler:compile jar:jar install:install -DskipTest:true`

After building the project, if there are still errors (such as the app module not finding a dependency) try the following:
* The `io module` has a sub-project called `io-common`. Directly `clean` and `build` this module, then `clean` and `build` the `io module`, and then the `app module`.
* Directly clean and build the app module (to correctly generate all the jars in the target folder).

## Region Interpolation Methods installation and configuration.

### SPTMesh
SPTMesh requires a 32 bit JDK to be executed within the SPT-DataLab app. To do this:
 - If running the project using the **.jar** of the project, use `<path_to_jdk_or_jre>\bin\java.exe -jar SPTDataLab.jar`, or use a 32 bit jdk as default in your OS.
 -  if using **NetBeans**, right click on the **app project -> properties -> compile -> on java platform drop-down**, select the path to a **32 bit JDK installation**.

**Note:**

Currently, SPTMesh can only run on a Windows OS and was built with VS 2017. You must have the C++ Redistributable for Visual Studio installed. This includes the redistributables for version (**to be safe**): 2008, 2010, 2015, 2017 X86.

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
Secondo is available at http://dna.fernuni-hagen.de/secondo/. It can be installed from source, but a virtual machine can also be downloaded and used. In both cases you may needed to install the **RegionInterpolation2 algebra**.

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
* If running using an IDE, this file must be located in **...\SPT-DataLab\modules\app\**.