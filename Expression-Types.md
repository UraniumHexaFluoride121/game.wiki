
## Expression Types
When expressions are used for different things, they may have access to different information and require a different output. For example, `ConnectedTexture` expressions have access to all the information about the level and block being evaluated, and require a boolean as an output. Each of these different use cases therefore have different functions and predefined values available to them. Each type of expression and their functions and values are listed on this page. 

There are, however, certain predefined values and functions that are available to all expression types, listed here:

### Predefined Values
* `true`, a boolean value of `true`.

* `false`, a boolean value of `false`.

* `null`, a `null` value.

### Functions
* `pos`, a function returning a `position` object.

     - Argument 1, a number representing the `x`-value of the position.

     - Argument 2, a number representing the `y`-value of the position.

***

## ConnectedTexture Expression

As detailed in the `Expression` tutorial page, `ConnectedTexture` expressions are used to determine whether an element of the texture should be rendered. They must therefore always return a boolean value to work.

### Predefined Values
* `u` (up), `d` (down), `l` (left), `r` (right), `ul` (up and left diagonally), `ur`, `dl` or `dr`, each of these a `position` object containing the position of the block being evaluated, offset by one square in each direction specified, for example `dr` is the position one square down and to the right of the evaluated block.

* `this`, the block being evaluated, as a `BlockLike` object.

### Functions
* `block`, a function returning a `BlockLike` object from the specified position and layer. If no block is found, returns `null`.

     - Argument 1, a `position` specifying which level coordinate to retrieve the block from.

     - Argument 2 (optional), a `string` containing the name of the `ObjectLayer` to retrieve the block from. If not included, will retrieve the block from the same layer as the evaluated block is on (defaults to `this.layer`). 

* `existsBlock`, a function that returns `true` or `false` based off if there exists any block at a specified position.

     - Argument 1, a `position` specifying which level coordinate to check for a block at.

     - All subsequent arguments (optional), accepts an arbitrary number of `string` arguments containing the name of the `ObjectLayer` to check. If any of the specified layers contain a block, will return `true`. If no such arguments specifying layers are provided, will check all layers for blocks.

* `existsBlockWithCollision`, a function that returns `true` or `false` based off if there exists any block at a specified position, that has collision enabled.

     - Argument 1, a `position` specifying which level coordinate to check for a block at.

     - All subsequent arguments (optional), accepts an arbitrary number of `string` arguments containing the name of the `ObjectLayer` to check. If any of the specified layers contain a block with collision, will return `true`. If no such arguments specifying layers are provided, will check all layers for blocks.