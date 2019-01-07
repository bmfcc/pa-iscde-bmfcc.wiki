# Overview:
This plug-in is for UML functionalities to the PIDESCO.

## Functionalities:
When the view of UML is started, the UML of all classes present in the workspace is generated. 
Double click on a class in the UML, open that class in the Java Editor.
All classes in the UML have a button that show a list of options. A predefined option is to generate getters and setter, using a service from the CodeGenerator. This options are an extension point, this means that the remaining options are defined by each extension.

## Services:
* Generate a Figure with the UML of the class, giving a class path, e.g. "C:\workspace\...\ClassTest.java";
* Generate a List of Figure with UML Figures of each class giving a List of class paths.

## Extension Point:
The extension point available is "actions". This allows to add actions to the "Options" menu from each class. 
For this extension point is necessary to define a Label for the button and a class that implements the interface "IUMLActions". This interface has the method "buttonAction" where is defined the behavior, giving the name and path of the class, when the button is clicked:

**void buttonAction(String className, String classPath)**

