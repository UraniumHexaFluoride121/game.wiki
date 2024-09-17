### level.json
The `level.json` file is where all the primary level data is stored. This includes paths to the other game assets and block definitions. 

***

### Structure

* Root (object)

     - array `insertedSections`, a list of manually created level sections to be added to the game (optional)

       - objects containing level section data

         - string `path`, the path to the json file containing the `LevelSection` (required)

         - integer `heightOffset`, the number of blocks above the ground to place the level section (required, must be >= 0)

     - array `blocks`, a list of strings with the path to the block definitions (required)

       - strings containing the block definition files

***

### Example Files

A level with one level section and three blocks defined

```json
{
  "insertedSections": [
    {
      "path": "example_level_section.json",
      "heightOffset": 5
    }
  ],
  "blocks": [
    "player.json",
    "example_block_1.json",
    "example_block_2.json"
  ]
}
```