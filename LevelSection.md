### LevelSection
A `LevelSection` is a file manually definined a portion of the level that can be inserted by listing it in `level.json`. A `LevelSection` has a list of "pages", which can only define one block for a given position, meaning that if multiple blocks are needed in the same position (but on a different `ObjectLayer`), a second page can be used in the same file.

***

### Usage
To create a page of a `LevelSection`, you first need to define a grid of blocks. This is done in the `blocks` array in the page. This array consists of a series of strings, where each string is a row. The characters in the string then define which blocks the row consists of:

```json
{
  "blocks": [
    "  ----",
    "---###"
  ]
}
```

Each character in the row strings represents a single block. This example has two rows, the top row containing two spaces and four "-" blocks, and the bottom row having three "-" blocks and three "#" blocks. The different characters are used to place blocks in the position they appear in the array, with the exception of blank spaces, which are used for spots we want to leave empty and not place a block there. We have two different types of blocks in this case, the "-" block and the "#" block. To define what a "-" and a "#" block actually are, we use the `key` object in this page. Each page is an object that has its own `blocks` grid and `key` for that grid. Here's the same example with the `key` included:

```json
{
  "blocks": [
    "  ----",
    "---###"
  ],
  "key": {
    "-": "sand",
    "#": "stone"
  }
}
```

Here you can see that the `key` defines the "-" block to be `sand` and the "#" block to be `stone`. In general, any character that appears in the `blocks` array must then be defined by creating a string item in the `key` object containing the block name as shown above. The blank space character is always treated as no block, even if it is defined in the `key`. The name of the block we use is the same name the block was assigned in its block definition file.

The blocks in a row always start placing from left to right in the level. The rows can be up to 60 blocks wide, since that's the width of the level. Rows that are shorter will be filled with blank spaces to the right, and rows that are longer will be ignored past 60 blocks. This means that the blocks in the above example are equivalent to having 60-block long rows:

```json
{
  "blocks": [
    "  ----                                                      ",
    "---###                                                      "
  ]
}
```
An X-offset to the right can be achieved by simply adding blank spaces to the start of all the rows.

The Y-level the blocks get placed on is by default as low as possible. The bottom row is placed just above the world floor, with all subsequent rows being stacked on top of it, each one being one block higher up than the next. When using `LevelSection` in the `level.json` file, a `heightOffset` can be defined. A `heightOffset` of 5, for example, will place all the blocks 5 blocks higher up. Negative offsets are not allowed since this would result in the blocks being beneath the floor.

> [!IMPORTANT]
> There needs to be a `player` block included in one of the level sections. While the game theoretically supports multiple `player` blocks being in play simultaneously, it is generally not recommended to have more than one. The camera will only focus on one of them.

If we then want multiple blocks of different `ObjectLayer` to be in the same world position, we have to put them on separate pages. All the examples so far have been of one page object. These pages then need to go in an encapsulating array:

```json
[
  {
    "blocks": [
      "  ----",
      "---###"
    ],
    "key": {
      "-": "sand",
      "#": "stone"
    }
  }
]
```

If you then have multiple pages inside the array, all the blocks from all pages will be added. As mentioned previously, each page has its own block grid and key for that grid specifically. If two blocks on different pages are added at the same position, both will be added. If, however, these blocks are on the same `ObjectLayer`, it would be impossible for both to be added, and one of them therefore has to be removed. The last block placed will overwrite all previous blocks, and since the pages are placed in the same order listed in the array, the block in the last page will be the one ultimately added to the level. Here's an example of a two page file:

```json
[
  {
    "blocks": [
      "  ----",
      "---###"
    ],
    "key": {
      "-": "sand",
      "#": "stone"
    }
  },
  {
    "blocks": [
      "##  --",
      "---"
    ],
    "key": {
      "-": "sand_background"
      "#": "stone_background"
    }
  }
]
```

Remember that the grids do not have to be the same size and the keys do not have to have the same definitions across pages. Each page is added separately according to the rules above.

> [!TIP]
> It may be a good idea for larger `LevelSection` files to use one page for each `ObjectLayer` as a way of grouping the block types together, and to avoid unintentional overwriting of blocks by different pages placing blocks on the same `ObjectLayer`. Naming of blocks in the `key` should also ideally represent the block being placed, for example by using letters ("L" for leaves, "W" for wood, "S" for stone)

### Marker key
You can not only add blocks with `LevelSection`, but also `LayoutMarker` objects used for procedural generation. This is done by defining a separate `markerKey`. This works the similarly to the way that `key` does, where characters in the `blocks` array are paired with block names, but this time we pair characters with a `LayoutMarker` name. Not only that, but we can specify a box within which the `LayoutMarker` is randomly placed. This is all done within a json object. Here's an example of a `LevelSection` with a single `markerKey` object:

```json
[
  {
    "blocks": [
      "   M  ",
      "      "
    ],
    "markerKey": {
      "M": {
        "type": "platform",
        "right": 5,
        "left": 2
      }
    }
  }
]
```

Here we have a marker `M` that is of type `platform`. This is an `LMTUnresolvedElement`, but any type of `LayoutMarker` can be used. The `right` and `left` define how far right and left the marker can be placed from its origin in the specified direction. This can also be done with `up` and `down`, although only the `type` value is required. By default the direction values will all be 0, making it guaranteed to be placed at the origin. 

> [!NOTE]
> Characters defined in the `markerKey` section do not need to be defined in the `key` section, and vice versa. You can still choose to define a character in both keys, and in that case a block will be placed as normal along with a `LayoutMarker`.

***

### Structure
* Root (array). Contains a list of page objects.

     - objects containing the page data

       - array `blocks`, a list of strings containing the block data (required)

         - strings with the block data

       - object `key`, an object containing the block definitions for the characters on the block data (optional)

         - strings with the key, listing the name of the corresponding block

       - object `markerKey`, an object containing the `LayoutMarker` definitions for the characters on the block data (optional)

         - strings with the key, with the corresponding `LayoutMarker` data in an object

           - string `type`, the name of the `LayoutMarker` (required)

           - integer `up`, the number of blocks up the marker can randomly be placed from the origin (optional, default value: 0)

           - integer `down`, the number of blocks down the marker can randomly be placed from the origin (optional, default value: 0)

           - integer `left`, the number of blocks left the marker can randomly be placed from the origin (optional, default value: 0)

           - integer `right`, the number of blocks right the marker can randomly be placed from the origin (optional, default value: 0)

***

### Example Files
```json
[
  {
    "blocks": [
      "      #     ###                                             ",
      "                                                            ",
      "      -                M                                    ",
      "    ###     --                                              ",
      "p           ----                                            "
    ],
    "key": {
      "p": "player",
      "-": "example_block_1",
      "#": "example_block_2"
    },
    "markerKey": {
      "M": {
        "type": "platform",
        "up": 1,
        "right": 3
      }
    }
  },
  {
    "blocks": [
      " ####                                                       ",
      "                                                            ",
      "                                                            ",
      "                                                            ",
      "                                                            ",
      "                                                            ",
      "                                                            "
    ],
    "key": {
      "#": "example_block_1"
    }
  }
]
```