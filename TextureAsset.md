# TextureAsset

Texture assets are json files that provide the information required to load textures, such as the path or a transform. The origin of a texture
is by default in the bottom left corner of a block, with X+ being right and Y+ being up. The origin can be changed using a transform with an offset in texture pixels, and scale can be used to stretch the image while keeping the origin unchanged, because the scaling is performed after the offsetting. 

As an example, a 16x16 texture on applied to standard block with and `xOffset` of 8 and `yScale` of 2 will have its origin half a block more to the right (bottom center), and will extend 16 texture pixels to the right and 32 texture pixels upwards because of the y-scaling. 

***

### Structure
* Root (object)
     - string `path`, the path to the image file used by this texture (required)
     - object `transform`, contains scale and offset (in texture pixels) for the texture (optional)
       - double `xOffset` (optional, default value: 0)
       - double `yOffset` (optional, default value: 0)
       - double `xScale` (optional, default value: 1)
       - double `yScale` (optional, default value: 1)

***

### Example files
Simple image with no transform:
```json
{
    "path": "example-folder/example-image.png"
}
```

Image with `xOffset` and `yScale`:
```json
{
    "path": "example-folder/example-image.png",
    "transform": {
        "xOffset": 6,
        "yScale": 1.5
    }
}
```

***

### Class hierarchy

```mermaid
graph TD;
    A("Renderable")-->B("TextureAsset");
    style A color:#FFFFFF, fill:#253627, stroke:#548F58
    style B color:#FFFFFF, fill:#25324C, stroke:#5184EB
```