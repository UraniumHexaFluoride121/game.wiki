### RenderEvent
Used to communicate with the animation / texture system when the game state changes or when things happen in the game. Events are generally propagated down through the chain of asset containers, allowing them to reach all the animation system. 

Here's a list of all currently defined events and when they are triggered:

* `onSwitchTo`, currently unused

* PhysicsObject-specific events:

     - `onBlockFalling`, triggers for a block when it goes from positive or zero upwards velocity to having downwards velocity.

     - `onBlockLand`, triggers for a block when it's on the ground if it wasn't on the ground in the previous tick.

* Player-specific events:

     - `onPlayerInputLeft`, triggers when the player starts inputting left movement.

     - `onPlayerInputRight`, triggers when the player starts inputting right movement.

     - `onPlayerInputStandingStill`, triggers when the player stops inputting both left and right (or inputs both simultaneously).

     - `onPlayerInputJump`, triggers when player successfully jumps.


***

### Blocks Class Hierarchy


```mermaid
graph TD;
    Renderable("Renderable"):::interfaceObj-->OrderedRenderable("OrderedRenderable"):::interfaceObj-->BlockLike;
    Tickable("Tickable"):::interfaceObj-->OrderedTickable("OrderedTickable"):::interfaceObj-->RegisteredTickable("RegisteredTickable"):::interfaceObj-->BlockLike;
    Deletable("Deletable"):::interfaceObj-->RegisteredTickable;
    CollisionObject("CollisionObject"):::interfaceObj-->BlockLike("BlockLike"):::abstractClassObj-->PhysicsObject("PhysicsObject"):::abstractClassObj-->PhysicsBlock("PhysicsBlock"):::classObj-->Player("Player"):::classObj;
    BlockLike-->StaticBlock("StaticBlock"):::classObj;

    classDef classObj color:#FFFFFF, fill:#25324C, stroke:#5184EB
    classDef abstractClassObj color:#FFFFFF, fill:#25324C, stroke:#5184EB,stroke-dasharray: 5 5
    classDef interfaceObj color:#FFFFFF, fill:#253627, stroke:#548F58
```