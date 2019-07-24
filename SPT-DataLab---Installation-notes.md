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
 - If running the project using the jar inside tha target folder in the app module, use <path to jdk or jre>\bin\java.exe -jar SPTDataLab.jar. Additionally, the jar must be called from inside SPTDataLab_libraries folder (located in target)
 -  if using NetBeans, right click on the app project -> properties -> compile -> on java platform dropdown, select the path to a JDK 32 bit

### PySpatioTemporalGeom
Python 2.7 and pip must be installed: https://www.python.org/downloads/release/python-2716/
pyspatiotemporalgeom library must be installed using pip install pyspatiotemporalgeom (official documentation: https://pypi.org/project/pyspatiotemporalgeom/).
However, using this method to install the library may not install the most recent version (at least, at the time of writting this document), and a manual installation must be performed. To do so, download the library (https://bitbucket.org/marmcke/pyspatiotemporalgeom/downloads/) and locate the python 2 folder on your system. Place the downloaded library inside the Lib\site-packages folder on python 2.
Finally, geomet library must also be installed using pip install geomet

### Secondo
The secondo database is made available using a VM located in University of Aveiro. In order to connect to this VM and use the secondo library, a University's VPN must be configured, or the user must be inside the University's campus.
To configure a VPN to University of Aveiro in windows 10, please follow this tutorial: https://www.ua.pt/stic/vpn_windows_10