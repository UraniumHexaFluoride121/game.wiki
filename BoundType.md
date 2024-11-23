### BoundType

When checking for collision, especially between `LayoutMarker` objects, different `BoundType` bounds are used. A `LayoutMarker` will typically generate multiple different hitboxes of different bound types, each used to denote different things. For example, the `collision` bound type is used to tightly encompass all blocks with player collision. When checking for collision, each `BoundType` has a maximum number of collisions to ignore before before a collision is counted. For the `collision` bound type, this is 0. As soon as any collision is found, it is counted. But for other types, for example the `overcrowding` `BoundType` allows for 2 ignored collisions, with the third one being counted. This is because `overcrowding` is only meant to take effect when there are too many collisions, not when there's just one collision. Here's the list of all `BoundType` types:

* `collision`, should encompass the blocks with player collision as tightly as possible around a `LayoutMarker`. Must always include all such blocks. Ignored collisions: 0

* `obstruction`, should be a rough keep-out zone where other markers cannot generate due to it possibly getting in the way of the player, or simply risking the blocks being too close to each other, which may look odd aesthetically. Ignored collisions: 0

* `overcrowding`, a bound type used to make sure that `LayoutMarker` objects don't group together too much. It allows for some grouping due to it allowing for a couple of ignored collisions, but once there are too many collision boxes, a collision will be counted if a new `LayoutMarker` if placed (assuming that the new `LayoutMarker` checks the `overcrowding` bounds). Ignored collisions: 2

* `jump_validation`, used for validating and simulating player jumps. A jump is considered possible from one platform to another if the simulated player enters the `jump_validation` bounds of the platform it is trying to jump toward. Ignored collisions: 0