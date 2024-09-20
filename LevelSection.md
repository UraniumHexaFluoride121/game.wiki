### LevelSection
A `LevelSection` is a file manually definined a portion of the level that can be inserted by listing it in `level.json`. A `LevelSection` can only define one block for a given position, meaning that if multiple blocks are needed in the same position (different `ObjectLayer`), a second, overlapping `LevelSection` has to be defined in a separate file. 

***

### Usage
To create a `LevelSection`, you first need to define a grid of blocks. This is done in the `blocks` array in the file. This array consists of a series of strings, where each string is a row. The characters in the string then define which blocks the row consists of:

```json
{
  "blocks": [
    "  ----",
    "---###"
  ]
}
```

Each character in the row strings represents a single block. This example has two rows, the top row containing two spaces and four "-" blocks, and the bottom row having three "-" blocks and three "#" blocks. The different characters are used to place blocks in the position they appear in the array, with the exception of blank spaces, which are used for spots we want to leave empty and not place a block there. We have two different types of blocks in this case, the "-" block and the "#" block. To define what a "-" and a "#" block actually are, we use the `key` object in the json file. Here's the same example with the `key` included:

```json
{
  "blocks": [
    "  ----",
    "---###"
  ],
  "key": {
    "-": "sand"
    "#": "stone"
  }
}
```

Here you can see that the `key` defines the "-" block to be `sand` and the "#" block to be `stone`. In general, any character that appears in the `blocks` array must then be defined by creating a string item in the `key` object containing the block name as shown above. The blank space character is always treated as no block, even if it is defined in the `key`. The name of the block we use is the same name the block was assigned in its block definition file.

The blocks in a row always start placing from left to right in the level. The rows can be up to 30 blocks wide, since that's the width of the level. Rows that are shorter will be filled with blank spaces to the right, and rows that are longer will be ignored past 30 blocks. This means that the blocks in the above example are equivalent to having 30-block long rows:

```json
{
  "blocks": [
    "  ----                        ",
    "---###                        "
  ]
}
```
An X-offset to the right can be achieved by simply adding blank spaces to the start of all the rows.

The Y-level the blocks get placed on is by default as low as possible. The bottom row is placed just above the world floor, with all subsequent rows being stacked on top of it, each one being one block higher up than the next. When using `LevelSection` in the `level.json` file, a `heightOffset` can be defined. A `heightOffset` of 5, for example, will place all the blocks 5 blocks higher up. Negative offsets are not allowed since this would result in the blocks being beneath the floor.

> [!IMPORTANT]
> There needs to be a `player` block included in one of the level sections. While the game theoretically supports multiple `player` blocks being in play simultaneously, it is generally not recommended to have more than one.

***

### Structure
* Root (object)

     - array `blocks`, a list of strings containing the block data (required)

       - strings with the block data

     - object `key`, an object containing the definitions for the characters on the block data (required)

       - strings with the key, listing the name of the corresponding block

***

### Example Files

```json
{
  "blocks": [
    "      #     ###               ",
    "                              ",
    "      -                       ",
    "    ###     --                ",
    "p           ----              "
  ],
  "key": {
    "p": "player",
    "-": "example_block_1",
    "#": "example_block_2"
  }
}
```