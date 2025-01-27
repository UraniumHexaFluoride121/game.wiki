
## Expression Types
When expressions are used for different things, they may have access to different information and require a different output. For example, `ConnectedTexture` expressions have access to all the information about the level and block being evaluated, and require a boolean as an output. Each of these different use cases therefore have different functions and predefined values available to them. Each type of expression and their functions and values are listed on this page. 

There are, however, certain predefined values and functions that are available to all expression types, listed here:

### Predefined Values
* `true`, a boolean value of `true`.

* `false`, a boolean value of `false`.

* `null`, a `null` value.

### Functions
* `pos[]`, a function returning a `position` object.

     - Argument 1, a number representing the `x`-value of the position.

     - Argument 2, a number representing the `y`-value of the position.

* `distanceToBorder[]`, this function calculates the distance from the world border on the `x`-axis for a given `position` or `x`-coordinate. Using this avoids hard-coding the level width when writing expressions. Returns a number representing the number of blocks away from the `x`-axis world border. Not intended to be used for values outside the world border.

     - Argument 1, either a number representing the `x`-coordinate, or a `position` that the function can then use the `x`-coordinate of

***

## ConnectedTexture Expression

As detailed in the `Expression` tutorial page, `ConnectedTexture` expressions are used to determine whether an element of the texture should be rendered. They must therefore always return a boolean value to work.

### Predefined Values
* `u` (up), `d` (down), `l` (left), `r` (right), `ul` (up and left diagonally), `ur`, `dl` or `dr`, each of these a `position` object containing the position of the block being evaluated, offset by one square in each direction specified, for example `dr` is the position one square down and to the right of the evaluated block.

* `this`, the block being evaluated, as a `BlockLike` object.

### Functions
* `block[]`, a function returning a `BlockLike` object from the specified position and layer. If no block is found, returns `null`.

     - Argument 1, a `position` specifying which level coordinate to retrieve the block from.

     - Argument 2 (optional), a `string` containing the name of the `ObjectLayer` to retrieve the block from. If not included, will retrieve the block from the same layer as the evaluated block is on (defaults to `this.layer`). 

* `existsBlock[]`, a function that returns `true` or `false` based off if there exists any block at a specified position.

     - Argument 1, a `position` specifying which level coordinate to check for a block at.

     - All subsequent arguments (optional), accepts an arbitrary number of `string` arguments containing the name of the `ObjectLayer` to check. If any of the specified layers contain a block, will return `true`. If no such arguments specifying layers are provided, will check all layers for blocks.

* `existsBlockWithCollision[]`, a function that returns `true` or `false` based off if there exists any block at a specified position, that has collision enabled.

     - Argument 1, a `position` specifying which level coordinate to check for a block at.

     - All subsequent arguments (optional), accepts an arbitrary number of `string` arguments containing the name of the `ObjectLayer` to check. If any of the specified layers contain a block with collision, will return `true`. If no such arguments specifying layers are provided, will check all layers for blocks.

* Property functions. There are certain blocks that can have various properties assigned to them. These can then be accessed through `ConnectedTexture` to change the appearance of the block based on the properties the block has. Each value type (int, string...) has its own function for getting properties of that type. The properties are accessed by name (a string). If the block does not have the property of the name specified, or if it does, but of the wrong type (if you try to access a integer property using the string property function), it will return `null`. Here are the different functions for accessing properties of different types:

  * `intProperty[]`, a function that retrieves an integer property from a active block. 

     - Argument 1, a string, the name of the property to retrieve

  * `booleanProperty[]`, a function that retrieves a boolean property from a active block. 

     - Argument 1, a string, the name of the property to retrieve

  * `stringProperty[]`, a function that retrieves a string property from a active block. 

     - Argument 1, a string, the name of the property to retrieve

***

## ResolverCondition

This type of expression is used by the procedural generator by `LMTUnresolvedElement` to determine which `LMTResolvedElement` it should become. It is evaluated by the `LayoutMarker` needing to be resolved, and should always return a boolean that determines whether the specified resolved element type should be picked or not. 

### Predefined Values
* `this`, the `LayoutMarker` being resolved.

* `region`, a `string` with the name of the region that the layout marker currently being resolved is in.

### Functions
* `posOffset[]`, returns a `position` offset from the position of the layout marker currently being evaluated. 

     - Argument 1, a number representing the `x`-value offset from the layout marker position.

     - Argument 2, a number representing the `y`-value offset from the layout marker position.

* `testCollision[]`, returns a boolean value depending on whether a hit box from a specified `from` position to a specified `to` position with a `BoundType` is colliding with the hit boxes of the surrounding `LayoutMarker` objects. Collisions follow the same rules as regular `LayoutMarker` collision checks.

     - Argument 1, a `position` representing the bottom left corner of the hit box.

     - Argument 2, a `position` representing the top right corner of the hit box.

     - Argument 3, a `string` with the name of the `BoundType` to test the hit box against.

* `rand[]`, returns a `true` or `false` value based on the probability provided. The probability should range between 0 (always returns `false`) and 1 (always returns `true`). Uses `PROCEDURAL` as it's random source.

     - Argument 1, a number representing the probability of returning `true`, between 0 and 1.


***

## GeneratorCondition

This type of expression is used by the procedural generator by `LMTResolvedElement` to determine which `GeneratorType` it should generate as. It is evaluated by the `LayoutMarker` needing to be generated, and should always return a boolean that determines whether the specified `GeneratorType` should be picked or not. 

### Predefined Values
* `this`, the `LayoutMarker` being generated.

* `region`, a `string` with the name of the region that the layout marker currently being generated is in.

### Functions
* `posOffset[]`, returns a `position` offset from the position of the layout marker currently being evaluated. 

     - Argument 1, a number representing the `x`-value offset from the layout marker position.

     - Argument 2, a number representing the `y`-value offset from the layout marker position.

* `testCollision[]`, returns a boolean value depending on whether a hit box from a specified `from` position to a specified `to` position with a `BoundType` is colliding with the hit boxes of the surrounding `LayoutMarker` objects. Collisions follow the same rules as regular `LayoutMarker` collision checks.

     - Argument 1, a `position` representing the bottom left corner of the hit box.

     - Argument 2, a `position` representing the top right corner of the hit box.

     - Argument 3, a `string` with the name of the `BoundType` to test the hit box against.

* `rand[]`, returns a `true` or `false` value based on the probability provided. The probability should range between 0 (always returns `false`) and 1 (always returns `true`). Uses `PROCEDURAL` as it's random source.

     - Argument 1, a number representing the probability of returning `true`, between 0 and 1.