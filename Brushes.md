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
* PrePivot = The location of the 'center' (brush coloured dot in UnrealEd) of the polys from the 'Pivot' (red cross in UnrealEd)
* Region = Object Reference to the zone a brush is in
* Rotation = Brush rotation (Roll (x-axis), Pitch (y-axis),  Yaw (z-axis))
* RotationRate = (Based on Unreal Wiki: The rotation speed of the Brush, this implies contiuous movement)

## Model object
The model object does not behave like descriped in Antonio Cordero's project for most Unreal Tournament maps. The only thing I could manage to find is that the 55th byte after the object properties contains an index with an object reference towards the Polys object. There are however maps with a different model which I have yet to explore.

## Polys object
The Polys object contains the all polys of the Brush. Each poly exists of one or more vertices and the associated properties.

# Recreating the geometry
The geometry is made up from vertices defined in the Polys object. Vertices are the corner coordinates of a polygon (a surface). The polygons together make the geometry of the brush.

The location of each vertex can be calculated by the following transformations:

1. Mainscale (scale)
1. Rotation.Roll (rotate)
1. Rotation.Pitch (rotate)
1. Rotation.Yaw (rotate)
1. Postscale (scale)
1. PrePivot (move)
1. Location (move)

## Scaling
The scale is calculated from the Pivot. A negative scale therefore implies that the vertex is mirrored from the pivot.

## Rotation
The number of degrees to rotate can be calculated by:  
`Degrees.Roll = (Rotation.Roll / 65536) * 360 * direction`  
The direction can be 1 or -1 and may differ between the rotators and scripts, currently I use 1 for Roll and -1 for Pitch and Yaw.

RotationRate sounds like a multiplication factor

## Move
Moving just adds the movement to the vertex coordinates.

## Note
These transformations work directly on the vertex. However, I think the UT way is to do these transformations for the vertices based on the center and then the transformation of the center based on the Pivot so the center moves along with the vertices.