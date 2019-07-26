SPT Data Lab is a tool for analysis of Spatio-Temporal Data. It can perform interpolation between 2 observations of deformable objects using different interpolation algorithms.  
Additionally, similarity metrics can be executed on geometries, such as jaccard index to check similarity between 2 geometries.

These features can be used through a command line interface or using a user graphical interface. This document contains instructions for using the command line interface only.  
For information on **how to use the application in GUI environment**, please [check this page](https://github.com/most-ieeta/SPT-DataLab/wiki/SPT-DataLab---GUI-Application).  
For information on how to **install the libraries for the different interpolation methods**, please [check this page](https://github.com/most-ieeta/SPT-DataLab/wiki/SPT-DataLab---Installation-notes)

### Command line interface instructions
SPT Data Lab can be executed without the UI, using a command line interface to perform operations such as interpolation and metrics calculation. The full range of command line options are as follows:
1. -i -> interpolation at instant
2. -p -> interpolation during period
3. -m -> metric
4. -h -> help and usage instructions
5. -c -> installations required for the interpolation and similarity metrics libraries

* **Interpolation at instant**
allows interpolation of 2 geometries at an instant between 0 and 1 using a specific interpolation method.

_Arguments_: -i < source > < target > < instant > < interpolation method > < file to save (optional) >

Usage example:

`"C:\Program Files (x86)\Java\jdk1.8.0_144\bin\java.exe" -jar SPTDataLab.jar -i "POLYGON ((949 781, 926 812, 891.6666656434536 796.66666620969772, 857.3333312869072 781.33333241939545, 823 766, 804 736, 807 689, 810 642, 833.6666673719883 612.99999913573265, 857.33333474397659 583.9999982714653, 881 555, 892 572, 909 576, 914 583, 922 580, 928 597, 920 640, 946 640, 968 647.5, 990 655, 949 781))" "POLYGON ((972 774, 955 806, 922 817, 905 816, 850 782, 822 755, 812 697, 812 656, 835 582, 848 565, 863 562, 876 576, 893 576, 899 583, 909 579, 917 592, 916 637, 962 632, 968 638, 990 640, 972 774))" 0.5 0`

A specific JDK 32 bit is specified to run the jar and SPTMesh will be used to calculate the interpolation at instant 0.5.
The result is printed on the console, but if a path to a file is specified, the result is saved on that file. If the file does not exist, it will be created, otherwise the file will be overwritten.

* **Interpolation during period**
allows interpolation of 2 geometries during period between 0 and 1 using a specific interpolation method and a number of samples (the frequency at which the interpolation is performed during the period).

_Arguments_: -p < source > < target > < number of samples > < interpolation method > < file to save (optional) >

Number of samples must be 2 or more. 2 Samples will return the wkt of source and target. 3 Samples will return the wkt of source, interpolation result at 0.5 and target. 1000 Samples will return the source, interpolation at instant 0.001, 0.002, 0.003, and so on.

Usage example:

`"C:\Program Files (x86)\Java\jdk1.8.0_144\bin\java.exe" -jar SPTDataLab.jar -p "POLYGON ((949 781, 926 812, 891.6666656434536 796.66666620969772, 857.3333312869072 781.33333241939545, 823 766, 804 736, 807 689, 810 642, 833.6666673719883 612.99999913573265, 857.33333474397659 583.9999982714653, 881 555, 892 572, 909 576, 914 583, 922 580, 928 597, 920 640, 946 640, 968 647.5, 990 655, 949 781))" "POLYGON ((972 774, 955 806, 922 817, 905 816, 850 782, 822 755, 812 697, 812 656, 835 582, 848 565, 863 562, 876 576, 893 576, 899 583, 909 579, 917 592, 916 637, 962 632, 968 638, 990 640, 972 774))" 200 0`

This will calculate 200 interpolations of the geometries. The result of all interpolations are printed on the console, but if a path to a file is specified, the results are saved on that file. If the file does not exist, it will be created, otherwise the file will be overwritten.

### interpolation methods:
        
0 - SPTMesh
        
1 - PySpatioTemporalGeom
        
2 - Secondo

**Note:** SPTMesh requires that both geometries have the same number of points.
### Metrics:
Given 2 geometries in wkt form and a similarity metric, calculates the similarity of the 2 geometries.
_Arguments_ must be passed in the form -m < geo1 > < geo2 > < metric > < file to save (optional) >

similarity metrics:
    
0 - Jaccard Index
        
1 - Hausdorff distance
        
usage example for similarity metric:

`"C:\Program Files (x86)\Java\jdk1.8.0_144\bin\java.exe" -jar SPTDataLab.jar -m "POLYGON ((949 781, 926 812, 891.6666656434536 796.66666620969772, 857.3333312869072 781.33333241939545, 823 766, 804 736, 807 689, 810 642, 833.6666673719883 612.99999913573265, 857.33333474397659 583.9999982714653, 881 555, 892 572, 909 576, 914 583, 922 580, 928 597, 920 640, 946 640, 968 647.5, 990 655, 949 781))" "POLYGON ((972 774, 955 806, 922 817, 905 816, 850 782, 822 755, 812 697, 812 656, 835 582, 848 565, 863 562, 876 576, 893 576, 899 583, 909 579, 917 592, 916 637, 962 632, 968 638, 990 640, 972 774))" 0`

This will calculate the Jaccard index between the 2 geometries provided and print to console the following result:
`Similarity: 20.177351538751232`
