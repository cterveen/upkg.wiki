Brushes are the building blocks of an Unreal Tournament maps geometry.

A brush object consists of three parts: a brush object, a model object and a polys object.

## Brush object
A brush object contains a series of object properties.

### Object properties
* Brush = Object reference to the Model object
* CsgOper = Brush CsgTypes (CSG_Active, CSG_Add, CSG_Substract, CSG_Intersect, CSG_Deintersect)
* Location = Location of the Pivot (red cross in Unreal Ed) from the centre (0,0,0)
* MainScale = Brush scaling and transformation (X, Y, Z, Sheerrate, Sheeraxis)
* PolyFlags = Flags for each of the polys (see UT_Package_Format document)
* PostScale = Brush scaling and transformation (X, Y, Z, Sheerrate, Sheeraxis)
* PrePivot = The location of the center (brush coloured dot in UnrealEd) of the polys from the Pivot (red cross in UnrealEd)
* Region = Object Reference to the zone a brush is in
* Rotation = Brush rotation (Roll (yz-axis), Pitch (xz-axis),  Yaw (xy-axis)
* Rotation rate = (I guess a multiplicationrate for the rotation)

## Model object
The model object does not behave like descriped in Antonio Cordero's project for most Unreal Tournament maps. The only thing I could manage to find is that the 55th byte after the object properties contains an index with an object reference towards the Polys object. There are however maps with a different model which I have yet to explore.

## Polys object
The Polys object contains the all polys of the Brush. Each poly exists of one or more vertices and the associated properties.

### Location and transforming
The location of each vertex can be calculated by the following transformations:

1. Mainscale
1. Rotation.Roll
1. Rotation.Pitch
1. Rotation.Yaw
1. Postscale
1. PrePivot
1. Location