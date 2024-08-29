# TextureAsset
Texture assets are json files that provide the information required to load textures, such as the path or a transform.

### Structure
Root (object)
> string `path`, the path to the image file used by this texture (required)
> 
> object `transform`, contains scale and offset for the texture (optional)
> > 
> > float `xOffset` (optional)
> > 
> > float `yOffset` (optional)
> > 
> > float `xScale` (optional)
> > 
> > float `yScale` (optional)