### level.json
The `level.json` file is where all the primary level data is stored. This includes paths to the other game assets and block definitions. 

***

### Structure

* Root (object)

     - array `insertedSections`, a list of manually created level sections to be added to the game (optional)

       - objects containing level section data

         - string `path`, the path to the json file containing the `LevelSection` (required)

         - integer `heightOffset`, the number of blocks above the ground to place the level section (required, must be >= 0)

     - object `spawnLocation`, an object that specifies the `x` and `y` coordinates to spawn new players at (required)

       - float `x` (required)

       - float `y` (required)

     - array `blocks`, a list of strings with the path to the block definitions (required)

       - strings containing the block definition files

     - array `regionTypes`, a list of all possible regions that could be generated (required)

       - objects containing region definition data

         - string `name`, the name of the region type (required)

     - array `regions`, a list of the order and way to generate the regions (required)

       - objects containing region generation data

         - string `name`, the region type to be generated (required, must be defined in the `regionTypes` array)

         - int `min`, the minimum height that this region can generate, in blocks (required)

         - int `max`, the maximum height that this region can generate, in blocks (required)

     - object `layoutMarkerData`, an object containing the path to the files with `LayoutMarker` data (required)

       - strings with the name of the `LayoutMarker`, with the value being the path to the data for that `LayoutMarker` (required, all data-containing `LayoutMarker` types must be included)

     - object `generationData`, an object containing the path to the files with `GeneratorType` data (required)

       - strings with the name of the `GeneratorType`, with the value being the path to the data for that `GeneratorType` (required, all data-containing `GeneratorType` types must be included)

     - object `uiAssets`, includes a list of values with the paths to `TextureAssets` used for the UI. The name of the value defines which UI asset the `TextureAsset` should be used for. Here's the list of current assets, but it may quickly end up being out of date:

       - `seed_selector`, the box on the start screen to select the seed
       - `time_h`, the portion of the time tracker that shows the number of hours
       - `time_m`, the portion of the time tracker that shows the number of minutes
       - `time_s`, the portion of the time tracker that shows the number of seconds
       - `time_ms`, the portion of the time tracker that shows the number of milliseconds

     - string `glyphs`, the path to the file where all the glyphs are listed (required)

***

### Example Files

See the current `level.json` in the source code