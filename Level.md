### level.json
The `level.json` file is where all the primary level data is stored. This includes paths to the other game assets and block definitions. 

***

### Structure

* Root (object)

     - array `insertedSections`, a list of manually created level sections to be added to the game (optional)

       - objects containing level section data

         - string `path`, the path to the json file containing the level section (required)

         - integer `heightOffset`, the number of blocks above the ground to place the level section (required, must be >= 0)

     - array `blocks`, a list of strings with the path to the block definitions (required)

       - strings containing the block definition files