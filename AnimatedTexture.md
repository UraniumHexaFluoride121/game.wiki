### AnimatedTexture
`AnimatedTexture` provides a way to switch between a list of `Renderable` elements on a timer. By default, it loops through the elements in the order they appear in the array, but this can optionally be changed to pick a random frame from the array each time. It does not pass the game tick on to it's child elements, meaning that any `Renderable` that also implements `Tickable` is **not** supported. 

Additionally, a second array that allows for an initial start-up sequence that plays upon this texture being switched to by an `onSwitchTo` event. An example of such an event might be when the player jumps, and switches to the "jump" animation while sending an `onSwitchTo` event to the jump animation. This sequence will play at the start of the animation, and, once done, it goes back to looping like normal. Here's an example with two initial frames and three main frames: 

frame1 -> frame2 -> frame3 -> frame1 -> [`onSwitchTo` event] -> initialFrame1 -> initialFrame2 -> frame1 -> frame2 -> frame3 -> frame1 -> frame2

Initial frames are ignored if `pickRandomFrame` is enabled.

***

### Structure

* Root (object)
     - array `renderables`, the list of renderables to switch between (required)

       - objects containing the `renderable` to load (requires > 0)

         - string `type`, the class name of the `renderable` to be loaded (required)

         - string `path`, the path to the json file of that `renderable` (required)

     - array `initial`, the list of renderables used as the initial sequence (optional, default value: empty list)

       - objects containing the `renderable` to load

         - string `type`, the class name of the `renderable` to be loaded (required)

         - string `path`, the path to the json file of that `renderable` (required)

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

Two initial frames and a loop of two frames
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
    C("Tickable")-->D("AnimatedTickable");
    D-->B
    style A color:#FFFFFF, fill:#253627, stroke:#548F58
    style B color:#FFFFFF, fill:#25324C, stroke:#5184EB
    style C color:#FFFFFF, fill:#253627, stroke:#548F58
    style D color:#FFFFFF, fill:#253627, stroke:#548F58
```