### LevelSection
A `LevelSection` is a file manually definined a portion of the level that can be inserted by listing it in `level.json`. A `LevelSection` can only define one block for a given position, meaning that if multiple blocks are needed in the same position (different `ObjectLayer`), a second, overlapping `LevelSection` has to be defined in a separate file. 

***

### Structure
* Root (object)

     - array `blocks`, a list of strings containing the block data (required)

       - strings with the block data

     - object `key`, an object containing the definitions for the characters on the block data (required)

       - strings with the key, listing the name of the corresponding block
