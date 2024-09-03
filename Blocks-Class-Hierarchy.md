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