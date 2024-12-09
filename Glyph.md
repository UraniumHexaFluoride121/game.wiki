### Glyph
When rendering text in-game, a series of glyphs are used to represent the characters and symbols to be rendered. Each glyph is an image, with a specified `width`. This width is in texture pixels, although keep in mind that text elements are often scaled up compared to normal textures. After placing a given glyph, the next glyph gets offset to the right by the width of the glyph that was just placed. 

The glyph is expected to be a `TextureAsset` (even if it theoretically supports other types), which means that by default, the image will have its origin in the bottom left. The `width` parameter of the glyph is then expected to offset the origin of the next glyph enough to put it entirely on the right side of the previous one, plus an extra pixel or two of margin. Simply put, this means that a glyph image with a width of 7 pixels, for example, should have a width of about 8 - 9. 

Certain larger glyphs that need to appear partially below the line of text can use a y-offset on the `TextureAsset` to move the image down. The same can be done for glyphs that need more than the normal amount of margin. If only a small amount of extra margin is needed, a simple increase to the `width` should be sufficient. This method will, however, start to become problematic if a lot of margin is required, because the `width` only adds margin to the right. An x-offset can be used in conjunction with a width increase can solve this.

For glyphs that don't require a colour, such as alphanumeric characters, it is recommended to make them white, as the colour can then be modified using `colourFactor` in `TextureAsset` to easily change the colour. 

As mentioned previously, it is expected that the glyph `Renderable` be a `TextureAsset`, but that other types are supported. Not all types are fully supported though, here's a list of how different types may behave differently:

* `AnimatedTexture` does not receive game ticks or render events

* `ConnectedTexture` never receives a block update, meaning that it will never render any of its child elements

* `RandomTexture` does not receive render events, and each glyph will only ever be randomised once on a per-game basis, instead of a per-instance basis

* `EventSwitcherTexture` doesn't work because no render events are received

***

### Json Structure
As for how to register glyphs, that is done in a json file which has its path referenced in [the level.json file](https://github.com/UraniumHexaFluoride121/game/wiki/Level). The json structure looks like this:

* Root (object)

  - A series of objects containing the glyph data. The name given to each object is the glyph for which the data applies to

    - string `path`, the path to the `Renderable` to use as a glyph (required)

    - string `type`, the type of `Renderable` being referenced (required)

    - int `width`, the number of pixels in width that should be allocated to this glyph before rendering the next glyph (required)

Remember that all glyph types have to be included, and if the game tries to render a glyph that isn't listed here, it will throw an error informing you which glyph was missing.