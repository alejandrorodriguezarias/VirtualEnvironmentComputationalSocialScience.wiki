# Environment Generator
EnvironmentGenerator is an abstract class that must be implemented by the user who wants to use SEGAR to generate the environment of his model. This class has the basic functionalities to read a JSON file with information about the territorial divisions or relevant places to be represented and generate them in the model.

EnvironmentGenerator consists of the following functions:

## CreateCitySections

```C#
JObject sections = JObject.Parse(sectionsData.text);
JArray sectionsArray = (JArray)sections["sectionsData"];
polygons = GeneratePolygons(sectionsArray);
```