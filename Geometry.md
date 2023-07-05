The geometry file contains two very simple classes that are used to obtain the coordinates of the relevant territorial division or relevant place.

The Geometry and GeometryPlaces classes are used to read the Geometry JSON object that must contain the file used for the representation of the territorial division or the relevant places. This Geometry JSON object must contain an array of floats in the case of representing a single point or an array of arrays of floats in the case of representing several points.

The Geometry class is used to load multi-point JSON objects and the GeomtryPlaces class is for JSON objects containing a single geographic point.