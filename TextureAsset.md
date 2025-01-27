# TextureAsset

`TextureAsset` files provide the information required to load textures, such as the path or a transform. The origin of a texture is by default in the bottom left corner of a block, with X+ being right and Y+ being up. The origin can be changed using a transform with an offset in texture pixels, and scale can be used to stretch the image while keeping the origin unchanged, because the scaling is performed after the offsetting. 

As an example, a 16x16 texture on applied to standard block with and `xOffset` of 8 and `yScale` of 2 will have its origin half a block more to the right (bottom center), and will extend 16 texture pixels to the right and 32 texture pixels upwards because of the y-scaling. 

When specifying an `angle` in the transform, a counter-clockwise rotation of the specified number of degrees be done after applying the other transform elements. The texture will therefore always have its origin in the same position with the same dimensions, no matter the rotation.

An optional `colorFactor` can be specified to multiply the colour of the texture. This can be useful to quickly create colour variations of a texture, as several texture assets can be created of a single image, each with different colour modifiers. The `colorFactor` is specified per-channel, meaning that the red, green, blue and alpha channels each get their own multiplier.

***

### Structure
* Root (object)
     - string `path`, the path to the image file used by this texture (required)

     - object `transform`, contains scale and offset (in texture pixels) for the texture (optional)

       - float `xOffset` (optional, default value: 0)

       - float `yOffset` (optional, default value: 0)

       - float `xScale` (optional, default value: 1)

       - float `yScale` (optional, default value: 1)

       - float `angle`, the counter-clockwise angle to rotate the texture by, in degrees (optional, default value: 0)

     - object `colorFactor`, contains the multipliers used for each colour channel (optional)

       - float `r`, the multiplier for the red channel (optional, default value: 1)

       - float `g`, the multiplier for the green channel (optional, default value: 1)

       - float `r`, the multiplier for the blue channel (optional, default value: 1)

       - float `a`, the multiplier for the alpha channel (optional, default value: 1)

***

### Example Files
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

Image with a red tint, achieved by reducing the amount of green and blue:
```json
{
  "path": "example-folder/example-image.png",
  "colorFactor": {
    "g": 0.8,
    "b": 0.8
  }
}
```

***

# MultiTextureAsset

Often times when using `TextureAsset`, you will have many textures with the same transform, and this will require you to tediously copy-paste the json file for each individual texture. It becomes even more tedious if you ever need to change the transform, as it will need to be done in each file. 

To alleviate this issue, there is a variant of the `TextureAsset` that can be used to simultaneously create assets for a list of provided images, all with a single transform, in the same file. The process of creating a `MultiTextureAsset` is the same as for the regular `TextureAsset`, except that instead of a `path` property with an attached `string` value, you have a `paths` property with an array of `string` values. 

Referencing the path to a `MultiTextureAsset` is a bit different to how json files are normally referenced. It is usually enough to simply reference files by path, but since the `MultiTextureAsset` contains multiple images, you need to be more specific. The way this is done is by adding the image file name after a `#` at the end of the assets path.

```json
"path": "example-folder/example-multi-texture-asset.json#example-image.png"
```

When referencing the `MultiTextureAsset` like in the example above, it will use the image named `example-image.png` defined in the `MultiTextureAsset`. The accompanying `MultiTextureAsset` might look like this:

```json
{
  "paths": [
    "example-folder/example-image.png",
    "example-folder/example-image-2.png"
  ],
  "transform": {
    "angle": 90
  }
}
```

Notice that when referencing, we reference a specific image by adding `#example-image.png` to the end of the `MultiTextureAsset` path. We do not need the full path of the image to be added, only the name and file extension. This is to make typing the references easier, and is possible because the `MultiTextureAsset` _does_ have the full path available to it. In theory, this could cause a problem if a `MultiTextureAsset` contains two images with the same names, but in different folders, as the names would be identical, and the only way to differentiate them would be the full path. However, considering that this would only happen in the presence of a bad naming scheme, and even then, only rarely, it's a sacrifice I'm willing to make. 

> [!WARNING]
> Despite this variant of `TextureAsset` being called `MultiTextureAsset`, it does not have its own `type`. When referencing texture resources, you will typically be required to provide the `type` and `path` for resource being accessed, and for `MultiTextureAsset` the `type` is simply `TextureAsset`. This is because `MultiTextureAsset` exists in name only, and internally, when creating one, the game will simply create a series of regular `TextureAsset` objects with weird path names that include a `#` + an image name. These obviously don't correspond to an actual path, but it does mean that when trying to access a `MultiTextureAsset` through one of these paths, the game will actually be pointed to one of the temporary, internal `TextureAsset` objects. You must therefore use the type `TextureAsset`, because that's what it is internally.

***

### Structure
* Root (object)

     - array `paths`, the list of images that can be referenced with this `MultiTextureAsset` (required)

       - strings with the path to the image

     - object `transform`, contains scale and offset (in texture pixels) for the texture (optional)

       - float `xOffset` (optional, default value: 0)

       - float `yOffset` (optional, default value: 0)

       - float `xScale` (optional, default value: 1)

       - float `yScale` (optional, default value: 1)

       - float `angle`, the counter-clockwise angle to rotate the texture by, in degrees (optional, default value: 0)

     - object `colorFactor`, contains the multipliers used for each colour channel (optional)

       - float `r`, the multiplier for the red channel (optional, default value: 1)

       - float `g`, the multiplier for the green channel (optional, default value: 1)

       - float `r`, the multiplier for the blue channel (optional, default value: 1)

       - float `a`, the multiplier for the blue channel (optional, default value: 1)

***

### Example Files

```json
{
  "paths": [
    "example-folder/example-image.png",
    "example-folder/example-image-2.png"
  ],
  "transform": {
    "angle": 90
  }
}
```

### Class Hierarchy

```mermaid
graph TD;
    A("Renderable")-->B("TextureAsset");
    style A color:#FFFFFF, fill:#253627, stroke:#548F58
    style B color:#FFFFFF, fill:#25324C, stroke:#5184EB
```