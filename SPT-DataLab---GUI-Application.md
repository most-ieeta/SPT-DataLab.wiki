This page is intended for anyone who wants to use the SPT-DataLab application in GUI mode. Here it is given an overview of the functionalities this application has and some key considerations when using it.

# Editing and Interpolation Menu

After executing the application in ui mode (see the installation page for details), if it is the first time being used, you will be prompted do select a folder with images (in jpg, bmp, png, etc...) and then another window to select a folder with files with the coordinates of the geometries. The next time the application starts, the application asks the users if he/she wants to reuse the previously used dataset, or change to another one.

## Datasets: file types, nomenclatures and organization
When using the application in UI mode, the dataset provided with the moving objects must respect a certain nomenclature and organization. 

### Expected files in the dataset
When starting the application, it is expected that the user provides:
1. a directory with images (bmp, jpeg, png) containing observations of a moving object throught time
2. a directory with files (wkt) containing the coordinates for both source and target for each period of observation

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

# SPT Data Workflow Menu

This menu contains several functionalities related to spatio-temporal data preprocessing and evaluation pipeline.

## WKT file format

The main input for several functionalities is a file containing the temporal evolution of a geometry (with a WKT extension). Such file format contains a representation per line. Each line may contain two semicolon-separated values: a timestamp representation (integer number) and the polygon WKT (well-known text) representation of the corresponding polygon, as in the following example:

```
0;POLYGON ((402 414, 404 412, 405 413, 406 413, 407 414, 408 414, 408 412, 410 410, 412 412, 402 411, 403 412, 402 413, 402 414))
63;POLYGON ((275 164, 276 176, 234 204, 217 194, 202 201, 184 191, 157 193, 145 180, 104 186, 88 168, 64 185, 42 171, 16 174, 1 191, 1 473, 16 483, 433 174, 386 147, 362 155, 355 166, 313 160, 310 167, 275 164))
66;POLYGON ((210 144, 202 158, 216 169, 208 178, 169 661 151, 647 165, 660 175, 435 174, 428 159, 398 156, 374 168, 330 165, 275 166, 265 170, 240 140, 210 144))
```

In most functionalities, the timestamps may be ommitted. In this case, the system would consider that the WKTs represent geometry evolution during sequential timestamps with no gaps.

## Integration with external tools 

- External segmentation tools
  - Segment image manually: runs [segmenter](https://github.com/most-ieeta/preprocessing_extraction) over an image file. 
  - Place geometry in image: runs [draw_wkt](https://github.com/most-ieeta/preprocessing_extraction) to place a geometry (in a WKT file) over an image. Image with the geometry is saved in a file.
  - Create filters: runs [hsv](https://github.com/most-ieeta/preprocessing_extraction) to create a *filters file* to be used in image/video segmentation 
  - Automatically segment image using a filter file: runs [auto_segmenter](https://github.com/most-ieeta/preprocessing_extraction) to segment an image using a *filters file*.
  - Automatically segment video using a filter file: runs [auto_segmenter](https://github.com/most-ieeta/preprocessing_extraction) to segment a video using a *filters file*.
  - Open video frame extraction tool: open [frame_extractor](https://github.com/most-ieeta/preprocessing_extraction).
  - Extract frames from video (fixed size sampling): runs [frame_extractor](https://github.com/most-ieeta/preprocessing_extraction) to extract frames from a video at fixed size intervals.

- External geometry simplification and matching tools
  - Open matching-aware geometry simplification tool: opens [simplifier](https://github.com/most-ieeta/preprocessing_extraction).
  - Run matching-aware geometry simplification for a pair of geometries: runs [simplifier](https://github.com/most-ieeta/preprocessing_extraction) to simplify geometries considering they would be matched.
  - Simplify a set of geometries using Matching-Aware Simplification: runs [simplifier](https://github.com/most-ieeta/preprocessing_extraction) to simplify a set of geometries in a WKT file.
  - Open matching-aware geometry simplification tool: runs [calc_and_write_sptdatalab.m](https://github.com/most-ieeta/geometry_matching). 


## Internal tools
- Simplify a set of geometries using Douglas-Peucker distance-based strategy: simplify a set of geometries (in a WKT file) using Douglas-Peucker method
- Simplify a set of geometries using Visvalingam-Whyatt area-based algorithm: simplify a set of geometries (in a WKT file) using Visvalingam-Whyatt method.
- Scripts to load geometries into DBMS - discrete model: create the SQL scripts to load geometries (in a WKT file - with optional timestamps) into DBMS (object constructor uses PostGIS's syntax). User must inform the table name and the series name to be used.
- Scripts to load geometries into DBMS - continuous model: create the SQL scripts to load geometries (in a WKT file - with optional timestamps) into a spatio-temporal DBMS. Object constructors use the moving region syntax<sup>2</sup>. 
- Select key (distance-based) observations: use the distance-based <sup>1</sup> observation selection over a set of geometries (WKT file). The output is a WKT file with selected geometries.
- Identify distance-based intervals: use the distance-based <sup>1</sup> observation selection over a set of geometries (WKT file) and generate a file with identified intervals (timestamp idenfitied)
- Select observations at fixed intervals: use uniform sampling to select geometries in a WKT file (output is a WKT file).
- Evaluate interpolation algorithms over selected geometries - PySpatioTemporalGeom / Secondo interpolation: user should provide two WKT files. The first one contains all the observations while the second contains only selected observations. SPT DataLab runs the selected interpolation strategy (i.e. PySpatioTemporalGeom or Secondo interpolation) between the observations of the second file and compares the results with the original ones (in the first file). Interpolation results and several distance and similarity metrics are saved in output files.
- Try to make geometries valid: given a WKT containing a set of geometries, applies simplification and small point offsets to create valid polygons. There is no guarantee that all invalid geometries can be transformed into valid ones. 
- Create statistics for geometries file: creation of statistics for a set of geometries in a WKT file (e.g. number of geometries, avg/max/min area, ...).
- Filter geometries based on their area: remove geometries from a WKT file based on critera related to their area.
- Similarity and distance metrics: compute similarity and distance metrics between real observations (in a WKT file with timestamps and geometry representations) and geometries created using interpolation methods (also in a WKT file with timestamps and geometry representations).


<sup>1</sup>Distance-based observation selection was proposed in:

> Rogério Luís C. Costa, Enrico Miranda, Paulo Dias and José Moreira. 2020 **Sampling strategies to create moving regions from real world observations**. In *Proceedings of the 35th ACM/SIGAPP Symposium On Applied Computing (ACM SAC 2020)*. pp. 609-616. DOI: https://doi.org/10.1145/3341105.3374019. 


<sup>2</sup>Moving region SQL syntax:

> José Duarte, Paulo Dias, José Moreira (2019) **A Framework for the Management of Deformable Moving Objects**. *Geospatial Technologies for All - Selected Papers of the 21st - AGILE Conference on Geographic Information Science*. (LNGC): pp. 327-346


