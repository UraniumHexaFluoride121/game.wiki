### RenderOrder
The order in which a `Renderable` is rendered is determined by its `RenderOrder`. Overlapping `Renderables` with the same `RenderOrder` should be avoided, as while a priority will be picked, the behaviour is non-deterministic and a different priority will be picked each time the game is run. 

Here's the current list of render order values, where the values higher up are rendered first, meaning that they appear are further back:

* `solidColourBackground`, reserved only for the solid colour background, and may not be used by other `Renderable` objects

* `background`, intended to be used by non-collision static blocks behind the player

* `grass_back`, used for grass behind the player

* `player`, used for the player

* `block`, used for most static blocks

* `grass_front`, used for grass in front of the player

* `ui`, used for UI elements. Note that UI elements always render after blocks, regardless of render order