### LayoutMarker
When generating the level, the generator places `LayoutMarker` objects as indicators of where to generate blocks or where the player can jump from, for example. Each `LayoutMarker` has a type, specifically a `LayoutMarkerType`, usually shortened to `LMT`. 

For block generating types, the `LayoutMarker` type will go through several different stages as shown below:


```mermaid
graph LR;
    subgraph LMTUnresolvedElement
        direction TB
        LMUnresolvedCreation("LayoutMarker creation"):::creation;
    end

    LMTUnresolvedElement-->GenCondition;
    GenCondition("Resolve marker"):::condition-->LMTResolvedElement;

    subgraph LMTResolvedElement
        direction TB
        LMResolvedCreation("LayoutMarker creation"):::creation-->GeneratorType;
        GeneratorType("Determine GeneratorType"):::condition-->BoundsCheck;
        BoundsCheck("Check bounds overlap"):::action-->Jump;
        Jump("Simulate player jump"):::action;
    end

    LMTResolvedElement-->Next;
    Next("Generate next elements"):::action;

    classDef action color:#FFFFFF, fill:#25324C, stroke:#5184EB, stroke-dasharray: 5 5
    classDef condition color:#FFFFFF, fill:#253627, stroke:#548F58
    classDef creation color:#FFFFFF, fill:#3F2929, stroke:#D95B5B
```

In this graph, `LMTUnresolvedElement` and `LMTResolvedElement` are different `LMTypes` (Layout Marker Types) that the `LayoutMarker` can have. The red boxes are where a `LayoutMarker` can be created from, the green boxes are points where a choice has to be made using json, and the blue boxes are actions taken by the `LayoutMarker`. Normally, you would create the `LayoutMarker` with the type `LMTUnresolvedElement`, which is used to indicate which category of generation should be used, for example, `platform` is the name of the unresolved element used for all generation that the player is intended to jump on. 

It then gets resolved into an `LMTResolvedElement` using the conditions found in a json file (more information on this below). Resolving the `LayoutMarker` is done to determine which sub-category to generate, for example a `platform` may be resolved to `island_floating`, which is a sub-category of `platform`. Then, as an `LMTResolvedElement`, the next step is to pick the specific generation algorithm, the `GenerationType`. In the previous example with `island_floating`, deciding the `GeneratorType` determines the specific way that the island gets generated.

You can, of course, create a `LayoutMarker` as an `LMTResolvedElement`. By doing this, you would have skipped the resolution step and instead it would be forced into a resolved element of choice. In summary, when generating blocks, you can either specify only the rough category of object to generate by using an `LMTUnresolvedElement`, and let it decide the sub-category automatically, or force a specific sub-category by using an `LMTResolvedElement`.

***

### LMTUnresolvedElement

Here's a list of all the types of unresolved elements and their purpose:

* `platform`, used for all generation elements intended to be jumped on as a platform

Each of these has to have it's own json file, which is referenced to in `level.json`. This file is used to resolve the `LayoutMarker`, and once resolved, the type of the `LayoutMarker` will be changed to `LMTResolvedElement`. The structure of the json file has an array of json objects, each containing the name of a resolved element and a condition. When resolving, it will go top to bottom, testing each condition, and the first one that returns `true` will be the name of the resolved element that the `LayoutMarker` change its type to. If none of the conditions return `true`, an error will be thrown, so make sure to always have the last item in the list not have a condition (no condition will always return `true`), or make sure that there is no possible way for all conditions to return `false`. Here's the json structure:

* Root (object)

  - array `resolvesTo` (required)

    - objects containing the name of the `LMTResolvedElement` to resolve to, and the condition

      - string `name`, the name of the `LMTResolvedElement` to resolve to, if this one is picked (required)

      - string `condition`, a `ResolverCondition` (see Expression Types page) that returns `true` or `false` for whether this `LMTResolvedElement` should be picked (optional, default value: `true`)

Here's an example file with two potential `LMTResolvedElement` types. The first one is picked if the `LayoutMarker` is close to the border (using the `distanceToBorder[]` function), and the second one gets picked if the first fails:

```json
{
  "resolvesTo": [
    {
      "name": "island_attached",
      "condition": "distanceToBorder[this.pos] <= 20"
    },
    {
      "name": "island_floating"
    }
  ]
}
```

***

### LMTResolvedElement

Once the `LayoutMarker` has been resolved into an `LMTResolvedElement` (or if it was created as one from the beginning), we must now determine the specific generation algorithm, the `GenerationType`. This is done in almost the exact same way that an unresolved element gets resolved, by using a json file (referenced to in `level.json`) that contains a list of objects, each containing the name of a `GenerationType` and a condition. The structure is exactly the same as shown above, with two differences. The first is that the list is named `generatesAs` instead of `resolvesTo`, and the second if that the condition must be in the form of a `GeneratorCondition` instead of a `ResolverCondition`. The difference in expression type means that a different set of functions and values may be available (although most should be the same), see the [Expression Types](https://github.com/UraniumHexaFluoride121/game/wiki/Expression-Types#generatorcondition) page for more details.

### GeneratorType

Each `GeneratorType` represents a specific generation algorithm used to generate blocks in the world. Just like with the resolved / unresolved elements, there are also json files for `GeneratorType` types, although not necessarily all of them have json data. For the ones that do have jsons, they are referenced by `level.json`. The json files for `GeneratorType` specify the generation parameters that can be tweaked. Since each generation algorithm is unique, they will also have slightly different json structures. Here's a list of all `GenerationType` types, along with their json structures (note that all values are required):

* `forest_branch`, generates a three-point Bézier curve, with the first being attached to the closest world border (left or right), and then up or down a random amount of blocks from the `LayoutMarker` position. The last is placed at the `LayoutMarker` position, a couple blocks to the opposite side that the first point was placed at (if the first is placed on the right wall, the last gets a left offset by a few blocks). The middle point is placed roughly halfway between the first and last, offset up or down a random amount. After creating the curve, blocks are generated if they are within a certain distance from it, with that distance decreasing toward the end, making it thicker close to the wall. This is all generated using `woodBlock` in the json. 

    - root (object):

      - string `woodBlock`, the name of the block used for the wood

      - string `generateNextPlatformAs`, the name of the `LayoutMarker` for the next platform

* `island`, generates a line of blocks roughly 2-6 blocks to the left and right of the `LayoutMarker`, at the same height. Then it continues to generates more layers of blocks, each one lower down than the last, by insetting the left and right sides by up to about 3 blocks. This continues until it generates a layer with size 0 or less. Does the same thing above the initial layer, except it starts smaller, and is more likely to be inset by greater values. All of this is generated with the block specified using `block` in the json.

    - root (object)

      - int `forceAwayFromBorderProximity`, the maximum distance from the border that this `LayoutMarker` can to be for the generation to force the next `platform` to generate in the opposite direction. For example, if this is set to `10`, and the `LayoutMarker` is 5 blocks away from the left border, the next `platform` will be generated to the right of this one

      - string `block`, the name of the block used

      - string `generateNextPlatformAs`, the name of the `LayoutMarker` for the next platform