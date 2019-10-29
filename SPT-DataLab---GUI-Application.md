This page is intended for anyone who wants to use the SPT-DataLab application in GUI mode. Here it is given an overview of the functionalities this application has and some key considerations when using it.

## Datasets: file types, nomenclatures and organization
When using the application in UI mode, the dataset provided with the moving objects must respect a certain nomenclature and organization. 

### Expected files in the dataset
When starting the application, it is expected that the user provides:
1. a directory with images (bmp, jpeg, png) containing observations of a moving object throught time
2. a directory with files (wkt or corr) containing the coordinates for both source and target for each period of observation

For every 2 images, there should be a file with pixel coordinates for the object in those 2 images (1st image is source, 2nd is target). Images must have a numeric name zero-based and zero-padded to accommodate the largest observation - 0.jpg to 9.jpg, 00.jpg to 99.jpg, 000.jpg to 999.jpg, etc.

### Geometry File format
We accept WKT (Well Known Text) geometries, input as _.wkt_ text files.

The first line must contain the coordinates in wkt format of the source object, and the second line must contain the coordinates in wkt format of the target object. 

For methods requiring compatible matching (1 to 1 vertex matching), we assume that vertices of the same index on both polygons are the matched vertices.

Example of a valid _.wkt_ file:

`POLYGON((1052 987, 1090 1037, 1100 1064, 1096 1095, 1052 987))`

`POLYGON((1055 999, 1073 1015, 1104 1074, 1101 1106, 1055 999))`

This file states that there is a matching between point `(1052 987)` of the first polygon and of point `(1055 999)` of the second polygon for compatible interpolation methods.

### Geometry File nomenclature
For files with coordinates, the name must contain the following format: _x_y.wkt_, where x is the image of the source object, y is the next image of the set.

Valid examples: 
* 0_1.wkt: file containing polygons from 0.jpg and 1.jpg
* 00_01.wkt: file containing polygons from 00.jpg and 01.jpg

Invalid examples:
* 0_2.wkt: must use sequential snapshots; either 0_1.wkt or 1_2.wkt
* 00_1.wkt: must use same name as image (zero-based, zero-padded). This should be 00_01.wkt.

# Starting the Application in UI mode
After executing the application in ui mode (see the installation page for details), if it is the first time being used, you will be prompted do select a folder with images (in jpg, bmp, png, etc...) and then another window to select a folder with files with the coordinates of the geometries. The next time the application starts, the application asks the users if he/she wants to reuse the previously used dataset, or change to another one.

## Geometry edition

## Interpolation