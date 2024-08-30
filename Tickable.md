### Tickable
This interface is used by all classes that need to be able to keep track of time or update every frame. This can for example be used for animations. Includes the `tick` method, which allows for updates to happen every frame. 

***
### AnimatedTickable
A special variant of `Tickable` that includes methods that allow for events to be handled by certain animations. Currently, this is only the `onSwitchTo` method, which triggers for a texture object whenever the animating object that contains it switches to it (assuming that the animating object explicitly supports it).

```mermaid
graph TD;
    A("Tickable")-->B("AnimatedTickable");
    style A color:#FFFFFF, fill:#253627, stroke:#548F58
    style B color:#FFFFFF, fill:#253627, stroke:#548F58
```