# Object formats
These are the formats of the different objects

## Brush
* objectproperties

## Model
* objectproperties  
* 54 bytes - no idea  
* index - export property polys  
* 14 bytes - no idea  

## Palette

* objectproperties
* index - PaletteSize
* each PalletteSize
    * byte - Red
    * byte - Green
    * byte - Blue
    * byte - Alpha

## Polys

objectproperties  
* long - numPolys  
* long - arrayLength  
* each arrayLength  
    * index - numcoords  
    * float - base_x  
    * float - base_y  
    * float - base_z  
    * float - normal_x  
    * float - normal_y  
    * float - normal_z  
    * float - texu_x  
    * float - texu_y  
    * float - texu_z  
    * float - texv_x  
    * float - texv_y  
    * float - texv_z  
    * each numcoords  
        * float x
        * float y  
        * float z  
    * long - polyflags  
    * index - actor  
    * index - texture  
    * index - itemname  
    * index - ilink  
    * index - ibrushpoly  
    * short - panu  
    * short - panv

## Texture

* objectproperties
* byte - MipMapCount
* each MipMapCount
    * if (Version >= 63)
        * long - WidthOffset
    * index - MipMapSize
    * each MipMapSize
        * byte - MipMapValue
    * long - width
    * long - height
    * byte - bitswidth
    * byte - bitsheight