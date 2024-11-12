## Expression Objects
There are many different objects that can be accessed in expressions, and some of them have fields. This page contains a comprehensive list of all objects that have accessible fields, and descriptions of what those fields contain.

***

### BlockLike
* `layer`, the name of the `ObjectLayer` that this block is on, in the form of a `string`.

* `name`, a `string` with the name of the block type as provided in the block definition. 

* `pos`, a `position` object with the world coordinate that this block is at.

* `hasCollision`, a boolean value representing whether this block has collision or not.

### LayoutMarker
* `pos`, a `position` object with the world coordinate that this layout marker is at.

### Position
* `x`, a number with the `x`-value of this position

* `y`, a number with the `y`-value of this position