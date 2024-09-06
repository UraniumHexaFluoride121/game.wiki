### AnimatedTexture
`AnimatedTexture` provides a way to switch between a list of `Renderable` elements on a timer. By default, it loops through the elements in the order they appear in the array, but this can optionally be changed to pick a random frame from the array each time. Supports `RenderEventListener` and `Tickable` child elements. 

Whenever a new element is shown (random mode or not) an `onSwitchTo` event will be sent to the new element, if it's a `RenderEventListener`. This only happens when a _different_ element is picked, meaning that if the same element gets picked twice (in random mode for example) the event will only trigger for the first time it get picked.

Additionally, a second array that allows for an initial start-up sequence that plays upon this texture receiving a `RenderEvent`. A list of `RenderEvent` which will trigger the sequence needs to be defined for it to play, as the `RenderEvent` will otherwise be ignored by the sequence. This sequence will play at the start of the animation, and, once done, it goes back to looping like normal. Here's an example with two initial frames and three main frames: 

frame1 -> frame2 -> frame3 -> frame1 -> [`RenderEvent`] -> initialFrame1 -> initialFrame2 -> frame1 -> frame2 -> frame3 -> frame1 -> frame2

Initial frames are ignored if `pickRandomFrame` is enabled. Upon receiving a `RenderEvent`, it will always be passed to the currently active element, even if the `RenderEvent` also happens to trigger the initial sequence. Game ticks will also be passed to the active element, meaning that `Tickable` elements are supported.

***

### Structure

* Root (object)
     - array `renderables`, the list of renderables to switch between (required)

       - objects containing the `Renderable` to load (requires > 0)

         - string `type`, the class name of the `Renderable` to be loaded (required)

         - string `path`, the path to the json file of that `Renderable` (required)

     - array `initial`, the list of renderables used as the initial sequence (optional, default value: empty list)

       - objects containing the `Renderable` to load

         - string `type`, the class name of the `Renderable` to be loaded (required)

         - string `path`, the path to the json file of that `Renderable` (required)

     - array `startInitialEvents`, the list of `RenderEvent` that will trigger the initial sequence (optional, default value: empty list)

       - strings with the name of each `RenderEvent`

     - float `frameDuration`, the time (in seconds) that each frame is shown before switching (required)

     - boolean `pickRandomFrame`, whether to randomise the frame picked each time, or go in order (optional, default value: false)

***

### Example Files
Loop through a sequence of three frames

```json
{
  "renderables": [
    {
      "type": "TextureAsset",
      "path": "sequence/frame1.json"
    },
    {
      "type": "TextureAsset",
      "path": "sequence/frame2.json"
    },
    {
      "type": "TextureAsset",
      "path": "sequence/frame3.json"
    }
  ],
  "frameDuration": 0.25
}
```

Two initial frames that trigger `onSwtichTo` and a loop of two frames
```json
{
  "renderables": [
    {
      "type": "TextureAsset",
      "path": "sequence/frame1.json"
    },
    {
      "type": "TextureAsset",
      "path": "sequence/frame2.json"
    }
  ],
  "initial": [
    {
      "type": "TextureAsset",
      "path": "sequence/initialFrame1.json"
    },
    {
      "type": "TextureAsset",
      "path": "sequence/initialFrame2.json"
    }
  ],
  "startInitialEvents": [
    "onSwitchTo"
  ],
  "frameDuration": 0.5
}
```
Randomly switch to one of two frames every half second
```json
{
  "renderables": [
    {
      "type": "TextureAsset",
      "path": "sequence/frame1.json"
    },
    {
      "type": "TextureAsset",
      "path": "sequence/frame2.json"
    }
  ],
  "frameDuration": 0.5,
  "pickRandomFrame": true
}
```
***

### Class Hierarchy

```mermaid
graph TD;
    A("Renderable")-->B("AnimatedTexture");
    C("Tickable")-->B;
    D("RenderEventListener")-->B;
    style A color:#FFFFFF, fill:#253627, stroke:#548F58
    style B color:#FFFFFF, fill:#25324C, stroke:#5184EB
    style C color:#FFFFFF, fill:#253627, stroke:#548F58
    style D color:#FFFFFF, fill:#253627, stroke:#548F58
```