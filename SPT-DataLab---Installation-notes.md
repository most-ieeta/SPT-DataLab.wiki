**This page contains instructions on how to install SPT-DataLab and will be updated as new libraries are necessary or the project structure changes.**

## SPT-DataLab set up instructions
This application can only be executed on windows operative system (windows 10 recomended) and both java 8 (32bit) and maven (3.5 or higher) must be installed.

- **IMPORTANT**! The Maven project SPT_DataLab contains various modules, including the app module, wich contains the ui and interpolation methods to run via command line. It must be compiled with:
mvn clean:clean resources:resources compiler:compile jar:jar install:install -DskipTest:true

After building the project, if there are still errors (such as app module not finding a dependency) try the following:
* io module has a subproject called io-common. Directly clean and build this module, and clean and build io module, then app module
* directly clean and build app module (to correctly generate all jars in the target folder)

## Interpolation Library installation and configurations
To use all interpolation libraries (SPTMesh, PySpationTemporal, Secondo), it is necessary to install some tools or configurations.

### SPTMesh
SPTMesh interpolation library requires a 32 bit JDK to be executed within the SPT-DataLab app. To do this:
 - If running the project using the .jar of the project, use <path to jdk or jre>\bin\java.exe -jar SPTDataLab.jar, or use a 32 bit jdk as default in your OS.
 -  if using NetBeans, right click on the app project -> properties -> compile -> on java platform dropdown, select the path to a JDK 32 bit

### PySpatioTemporalGeom Library
To install and use PySpatioTemporalGeom:

1. Install `Python 2.7` and `pip` in your system https://www.python.org/.
2. Install PySpatioTemporalGeom with: `pip install pyspatiotemporalgeom`.

**Note:**
This method may not install the most recent version (at least, at the time of writting this document). If this is the case, a manual installation can also be performed. Download PySpatioTemporalGeom source code and locate the python 2.7 installation folder on your system. Place the source code in **Lib\site-packages** inside your python 2.7 installation folder.

3. Install the geomet library with: `pip install geomet`

PySpatioTemporalGeom documentation: https://pypi.org/project/pyspatiotemporalgeom/.

PySpatioTemporalGeom source code can be found at https://bitbucket.org/marmcke/pyspatiotemporalgeom/downloads/.

### Secondo
Secondo is available in the manufacturers [website](http://dna.fernuni-hagen.de/secondo/)
You must install and make the database available in server mode and create a database. Please follow the Secondo installation guide to do so.

Additionally, a text file must be supplied with name "secondo_config.txt" with the following information and structure:

host=< secondo server host >

port=< secondo server port number >

database_name=< name of the database created >

object_name=< name of the object to query, example: moving_region >


Currently, it is expected that this file is located in the same directory from where the project is running:
* If running from the .jar, this file must be in the same directory as the .jar.
* If running using an IDE, this file must be located in "...SPT-DataLab\modules\app\"