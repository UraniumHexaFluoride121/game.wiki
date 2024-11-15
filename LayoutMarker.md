### LayoutMarker
When generating the level, the generator places `LayoutMarker` objects as indicators of where to generate blocks or where the player can jump from, for example. Each `LayoutMarker` has a type, specifically a `LayoutMarkerType`, usually shortened to `LMT`. 

For block generating types, the `LayoutMarker` will go through several different stages as shown below:


```mermaid
graph LR;
    subgraph LMTUnresolvedElement
    direction LR
        LMCreation("LayoutMarker creation"):::creation;
    end

    LMTUnresolvedElement-->GenCondition;
    GenCondition("Generation condition"):::condition-->LMTResolvedElement;

    subgraph LMTResolvedElement
    direction LR
        BoundsCreation("Create bounds"):::action-->BoundsCheck;
        BoundsCheck("Check bounds overlap"):::condition;
    end

    classDef action color:#FFFFFF, fill:#25324C, stroke:#5184EB
    classDef abstractClassObj color:#FFFFFF, fill:#25324C, stroke:#5184EB,stroke-dasharray: 5 5
    classDef condition color:#FFFFFF, fill:#253627, stroke:#548F58
    classDef creation color:#FFFFFF, fill:#3F2929, stroke:#D95B5B
```