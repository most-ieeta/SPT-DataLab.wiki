This page contains helpful instructions to modify and add functionalities to SPT-DataLab, such as add new metrics or interpolation methods. This can be helpful if a developer with no understanding about SPT-DataLab implementation details to quickly add new functionalities or extend existing ones.
 ### Warning: The name of the packages, modules, classes and general project structure may not be updated in this page.

## Add new interpolation methods
On app module, package _ua.ieeta.sptdatalab.testbuilder.morphing_, class _InterpolationMethodEnum_, add the name of the new interpolation method and also add the same name in the list inside the method _getMethodsStringList()_ (this is used to show all available methods in a dropdown list). Next, create a new class in this package that implements interpolationMethod, and implement the necessary functions. This class is supposed to be an API and communicate directly with the interoplation method library being added. Finally, in _InterpolationMethodFacade_ class add as a private field the class just created with the new method, add a new case on every method and call the required functions there.

## Add new quality metrics