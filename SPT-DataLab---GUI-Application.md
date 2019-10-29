This page is intended for anyone who wants to use the SPT-DataLab application in GUI mode. Here it is given an overview of the functionalities this application has and some key considerations when using it.

## Datasets: file types, nomenclatures and organization
When using the application in UI mode, the dataset provided with the moving objects must respect a certain nomenclature and organization. 

### Expected files in the dataset
When starting the application, it is expected that the user provides:
1. a directory with images (bmp, jpeg, png) containing observations of a moving object throught time
2. a directory with files (wkt or corr) containing the coordinates for both source and target for each period of observation

For every 2 images, there should be a file with pixel coordinates for the object in those 2 images (1st image is source, 2nd is target). Images can have any name, but must be ordered in the order of their observation period in the directory (from left to right).

### File format
Files with pixel coordinates must have the same number of coordinates and have a correspondence between source and target geometries. The files must be either _.wkt_ or _.corr_:
* For _.wkt_ file, the first line must contain the coordinates in wkt format of the source object, and the second line must contain the coordinates in wkt format of the target object. Example of a valid _.wkt_ file:

`POLYGON((1052 987, 1090 1037, 1100 1064, 1096 1095, 1052 987))`

`POLYGON((1055 999, 1073 1015, 1104 1074, 1101 1106, 1055 999))`
* For _.corr_ files, the format must be, for each line, x and y for source, and corresponding x and y for target, all separated by a space. Example of a valid _.corr_ file:

`1052 987 1055 999 `

`1090 1037 1073 1015 `

`1100 1064 1104 1074 `

`1034 941 1001 875 `

`1052 987 1055 999 `

### File nomenclature
For images, we recommend adding a number and/or a date corresponding to the time of observation, such as "0_17_11_2005.jpg"

For files with coordinates, the name must contain the following format: x_y.z, where x is the image of the source object, y is the image of target object and z is either _wkt_ or _corr_. **Under revision!!!!!**


# Starting the Application in UI mode
After executing the application in ui mode (see the installation page for details), if it is the first time being used, you will be prompted do select a folder with images (in jpg, bmp, png, etc...) and then another window to select a folder with files with the coordinates of the geometries. The next time the application starts, the application asks the users if he/she wants to reuse the previously used dataset, or change to another one.

## Geometry edition

## Interpolation