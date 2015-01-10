UnrealTournament supports different Meshes: Mesh, LODMesh and SkeletalMesh.

# Objects
## Mesh

### Format
* objectproperties
* boundingbox - Primitive.Boundingbox
* boundingsphere - Primitive.BoundingSphere
* if (version >61)
    * long - Verts_Jump
* index - Verts_Count
* each Verts_Count
    * long - XYZ
* if (version > 61)
    * long - Tris_Jump
* index - Tris_Count
* each Tris_Count
    * short - VertexIndex1
    * short - VertexIndex2
    * short - VertexIndex3
    * byte - VertexIndex1_U
    * byte - VertexIndex1_V
    * byte - VertexIndex2_U
    * byte - VertexIndex2_V
    * byte - VertexIndex3_U
    * byte - VertexIndex3_V
    * long - Flags
    * long - TextureIndex
* index - AnimSeqs_Count
* each AbumSeqs_Count
    * index - Name
    * index - Group
    * long - Start_Frame
    * long - Num_Frames
    * index - Function_Count
    * each Function_Count
        * long - Time
        * index - Function
    * float - Rate
* long - Connects_jump
* index - Connects_count
* each Connects_count
    * long - NumVerTriangles
    * long - TriangleListOfset
* boundingbox - BoundingBox
* boundingsphere - BoundingSphere
* long - VertLinks_Jump
* index - VertLinks_Count
* each VertLinks_Count
    * long - VertLink
* index - Texture_Count
* each Texture_Count
    * index Texture
* index BoundingBoxes_Count
* each BoundingBoxes_Count
    * boundingbox - BoundingBoxes
* index BoundingSpheres_Count
* each BoundingSpheres_Count
    * boundingsphre - BoundingSpheres
* long - FrameVerts
* long - AnimVerts
* long - ANDFlags
* long - ORFlags
* vector - Scale
* vector - Origin
* rotator - RotOrigin
* long - CurPoly
* long - CurVertex
* if version == 65
    * float - TextureLOD?
* if version > 65
    * index - Texture_LOD_Count
    * each Texture_LOD_Count
        * float - TextureLOD

### Object properties

* None?

## LOD Mesh

### Format
The LODMesh is a subclass of Mesh, the data below is added to the Mesh. A LODMesh can be recognised by Tris_Count being 0.

Mesh
* index - CollapsePointThus_Count
* each CollapsePointThus_Count
    * short - CollapsePointThus
* index - FaceLevel_Count
* each FaceLevel_Count
    * short - FaceLevel
* index - Faces_Count
* each Faces_Count
    * short - WedgeIndex1
    * short - WedgeIndex2
    * short - WedgeIndex3
    * short - MaterialIndex_
* index - CollapseWedgeThus_Count
* each CollapseWedgeThus_Count
    * word CollapseWedgeThus
* index Wedges_Count
* each Wedges_Count
    * short - VertexIndex
    * byte - S
    * byte - T
* index Materials_Count
* each Materials_Count
    * long - Flags
    * long - TextureIndex
* index SpecialFaces_Count
* each SpecialFaces_Count
    * short SpecialWedgeIndex1
    * short SpecialWedgeIndex2
    * short SpecialWedgeIndex3
    * short SpecialMaterialIndex4
* long - ModelVerts
* long - SpecialVerts
* float - MeshScaleMax
* float - LODHysterisis
* float - LODStrength
* long - LoDMinVerts
* float - LODMorph
* float LODZDisplace
* index ReMapAnimVerts_Count
* each ReMapAnimVerts_Count
    * short ReMapAnimVerts
* long - OldFrameVerts

### Object properties

* none?

# Recreating a Mesh
To be explored

# Recreating a LODMesh
## Model
A LODMesh consists of a series of textured triangles in a 3 dimensional environment. The information required are the Verts (XYZ), Textures, Wedges, Faces, Materials, and SpecialVerts.

The Verts-array is a series of vertices that makes up the coordinates of each triangle. The X, Y and Z coordinate are in a 32 bit string, the X is in the first 11 bits, the Y in the second 11 bits and the Z in the last 10 bits. See the UT_Package_Format document for details on how to calculate these.

The faces make up the shape of the LODMesh, each face consists of 3 vertex references (VertIndex1-3) and a MaterialIndex. The location in the Verts array of the vertex references can be calculated by VertIndex + SpecialVerts.

The texture is made up by an UVMap. The texture is a flat representation of the model and each face is printed on there. The S and T value determine the coordinates in the texture that belong to each vertex where S is the horizontal value and 256-T is the vertical value.

## Animation
To be explored, additional required variables are AnimeFrames and FrameVerts. Basically the animation sequences are stored in the Verts-array, the vertex reference is calculated by VertIndex + SpecialVerts + AnimFrame * FrameVerts. Since above the AnimFrame is 0 this can be ommited.

