### LayeredTexture
`LayeredTexture` is a container object that provides a simple way of stacking multiple `Renderable` objects on top of each other into a single `Renderable`. It supports both `Tickable` and `RenderEventListener` child elements, and will pass game ticks and `RenderEvent` to all child elements. The order the `Renderable` elements appear in the list is also the order that the elements are rendered in. For example, the first element will be rendered first, with subsequent elements being rendered over the top of it, meaning that the first element will appear "behind" all the other ones.

***

### Structure

* Root (object)
     - array `renderables`, the list of renderables to stack (required)

       - objects containing the `Renderable` elements

         - string `type`, the class name of the `Renderable` to be loaded (required)

         - string `path`, the path to the json file of that `Renderable` (required)

***

### Example Files

Two images stacked on top of each other
```json
{
  "renderables": [
    {
      "type": "TextureAsset",
      "path": "example_texture_1.json"
    },
    {
      "type": "TextureAsset",
      "path": "example_texture_2.json"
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