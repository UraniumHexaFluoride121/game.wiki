### EventSwitcherTexture
The `EventSwitcherTexture` stores a list of `Renderables` (textures) that can be switched to upon receiving a `RenderEvent`. `RenderEventListener` and `Tickable` objects are supported. Each `Renderable` is paired with a unique `RenderEvent`, and upon this object receiving that event it will start rendering the paired element. That element will then stay selected until a new `Renderable` gets picked. Events that don't have a corresponding `Renderable` will not change the active texture. All events, including those not paired, will be passed to all textures that are a `RenderEventListener`. If the event causes a texture switch, the `onSwitchTo` event is passed to the newly selected texture. This is done after sending out the event that caused the switch.

The default texture (before any events to switch have been received) is automatically set to the first texture defined in the list. Game ticks are passed only to the active texture if it's a `Tickable` object.

***

### Structure

* Root (object)

     - array `renderables`, a list of objects containing the `Renderable` objects to be switched between

       -objects with the renderables

         - string `type`, the class name of the `Renderable` to be loaded (required)

         - string `path`, the path to the json file of that `Renderable` (required)

         - string `event`, the `RenderEvent` that activates this texture

***

### Example Files

Switch to a texture when the player jumps, switch back upon landing
```json
{
  "renderables": [
    {
      "type": "LayeredTexture",
      "path": "example_texture_1.json",
      "event": "onPlayerInputJump"
    },
    {
      "type": "TextureAsset",
      "path": "example_texture_2.json",
      "event": "onBlockLand"
    }
  ]
}
```

***

### Class Hierarchy

```mermaid
graph TD;
    Renderable("Renderable"):::interfaceObj-->LayeredTexture("LayeredTexture"):::classObj;
    Tickable("Tickable"):::interfaceObj-->LayeredTexture;
    RenderEventListener("RenderEventListener"):::interfaceObj-->LayeredTexture;

    classDef classObj color:#FFFFFF, fill:#25324C, stroke:#5184EB
    classDef abstractClassObj color:#FFFFFF, fill:#25324C, stroke:#5184EB,stroke-dasharray: 5 5
    classDef interfaceObj color:#FFFFFF, fill:#253627, stroke:#548F58
```