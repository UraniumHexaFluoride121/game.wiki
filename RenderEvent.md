### RenderEvent
Used to communicate with the animation / texture system when the game state changes or when things happen in the game. Events are generally propagated down through the chain of asset containers, allowing them to reach all the animation system. 

Here's a list of all currently defined events and when they are triggered:
* `onSwitchTo`, currently unused
