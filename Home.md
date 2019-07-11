....

### Command line interface instructions
SPT-DataLab can be executed without the UI, using a command line interface to perform operations such as interpolation and metrics calculation. The full range of command line options are as follows:
1. -i -> interpolation
2. -m -> metric
3. -h -> help and usage instructions
4. -c -> installations required for the interpolation and similarity metrics libraries

* **interpolation**
allows interpolation of 2 geometries at an instant between 0 and 1 using an interpolation method.
_Arguments_: -i <p> <q> <instant> <interpolation method> <file to save (optional)>
        interpolation methods:
        0 - JDuarte
        1 - Mckenney
        2 - Gutting
        usage example for interpolation: 
`"POLYGON ((949 781, 926 812, 891.6666656434536 796.66666620969772, 857.3333312869072 781.33333241939545, 823 766, 804 736, 807 689, 810 642, 833.6666673719883 612.99999913573265, 857.33333474397659 583.9999982714653, 881 555, 892 572, 909 576, 914 583, 922 580, 928 597, 920 640, 946 640, 968 647.5, 990 655, 949 781))" "POLYGON ((972 774, 955 806, 922 817, 905 816, 850 782, 822 755, 812 697, 812 656, 835 582, 848 565, 863 562, 876 576, 893 576, 899 583, 909 579, 917 592, 916 637, 962 632, 968 638, 990 640, 972 774))" 0.5 2 "save.txt"`
        
* **Metrics**:
Given 2 geometries in wkt form and a similarity metric, calculates the similarity of the 2 geometries.
_Arguments_ must be passed in the form -m <geo1> <geo2> <metric> <file to save (optional)>
        similarity metrics:
        0 - Jaccard Index
        1 - Hausdorff distance
        
        usage example for similarity metric:
        `-m "POLYGON ((949 781, 926 812, 891.6666656434536 796.66666620969772, 857.3333312869072 781.33333241939545, 823 766, 804 736, 807 689, 810 642, 833.6666673719883 612.99999913573265, 857.33333474397659 583.9999982714653, 881 555, 892 572, 909 576, 914 583, 922 580, 928 597, 920 640, 946 640, 968 647.5, 990 655, 949 781))" "POLYGON ((972 774, 955 806, 922 817, 905 816, 850 782, 822 755, 812 697, 812 656, 835 582, 848 565, 863 562, 876 576, 893 576, 899 583, 909 579, 917 592, 916 637, 962 632, 968 638, 990 640, 972 774))" 1 "save.txt"`
