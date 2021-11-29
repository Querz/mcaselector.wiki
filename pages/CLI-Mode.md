MCA Selector can be run in CLI mode without showing the UI. Using any command line parameter automatically
switches to CLI mode and doesn't start the GUI.
A cheat-sheet with all commands can be found [here](https://gist.githubusercontent.com/Querz/5e08c4ab863c2ad8b5da146dc4188ecb/raw/efc4b6990bce79ed4512e9a0a363c64afd7b7444/commands-diagram.png).

## Modes

| Mode | Parameter | Description |
| ---- | --------- | ----------- |
| Create selection | `--mode select` | Create a selection from a filter query and save it as a CSV file. |
| Export chunks | `--mode export` | Export chunks based on a filter query and/or a selection. |
| Import chunks | `--mode import` | Import chunks with an optional offset. |
| Delete chunks | `--mode delete` | Delete chunks based on a filter query and/or a selection. |
| Change NBT | `--mode change` | Changes NBT values in an entire world or only in chunks based on a selection. |
| Cache images | `--mode cache` | Generates the cache images for an entire world. |
| Generate image | `--mode image` | Generates a single image based on a selection. |

## Mandatory and optional parameters

### Mode: Create selection

| Parameter | Description | Mandatory |
| --------- | ----------- | :-------: |
| `--region <directory>` | The world's region folder for which to create the selection. | Yes |
| `--poi <directory>` | The world's poi folder. | No |
| `--entities <directory>` | The world's entities folder. | No |
| `--query <filter-query>` | The filter query to use to create a selection. | Yes |
| `--output <csv-file>` | The CSV-file to save the selection to. | Yes |
| `--radius <positive number>` | The radius for adjacent chunks to be selected | No, default `0` |

### Mode: Export chunks

| Parameter | Description | Mandatory |
| --------- | ----------- | :-------: |
| `--region <directory>` | The source world's region folder to export chunks from. | Yes |
| `--poi <directory>` | The source world's poi folder. | No, but needs `--output-poi` if specified |
| `--entities <directory>` | The source world's entities folder. | No, but needs `--output-entities` if specified |
| `--output-region <directory>` | The target region folder of the exported chunks. The directory MUST be empty. | Yes |
| `--output-poi <directory>` | The target poi folder. | Yes if `--poi` is specified |
| `--output-entities <directory>` | The target entities folder. | Yes if `--entities` is specified |
| `--query <filter-query>` | The filter query to use to export the chunks. | Yes if `--selection` is not set, otherwise No |
| `--selection <csv-file>` | The csv-file to load a selection from. | Yes if `--query` is not set, otherwise No |

### Mode: Import chunks

| Parameter | Description | Mandatory |
| --------- | ----------- | :-------: |
| `--region <directory>` | The target world's region folder to import chunks to. | Yes |
| `--poi <directory>` | The target world's poi folder. | No, but needs `--input-poi` if specified |
| `--entities <directory>` | The target world's entities folder. | No, but needs `--input-entities` if specified |
| `--input-region <directory>` | The source region folder to import the chunks from. | Yes |
| `--input-poi <directory>` | The source poi folder. | Yes if `--poi` is specified |
| `--input-entities <directory>` | The source entities folder | Yes if `--entities` is specified |
| `--offset-x <number>` | The offset in chunks in x-direction. | No, default `0` |
| `--offset-z <number>` | The offset in chunks in z-direction. | No, default `0` |
| `--overwrite` | Whether to overwrite existing chunks. | No, default `false` |
| `--selection <csv-file>` | A specific selection where to import chunks to. | No |
| `--input-selection <csv-file>` | A specific selection for the source world listing what chunks to import into the target world. | No |
| `--sections <range\|number[,...]>` | One or a range of section indices. A range has the format `<from>:<to>`, inclusive. Omitting `<from>` sets the lowest possible value, omitting `<to>` sets the highest possible value. `:` or `true` means _all_ sections. Multiple ranges or single indices can be defined by separating them with a comma. | No, default all sections |

### Mode: Delete chunks

| Parameter | Description | Mandatory |
| --------- | ----------- | :-------: |
| `--region <directory>` | The world's region folder to delete chunks from. | Yes |
| `--poi <directory>` | The world's poi folder. | No |
| `--entities <directory>` | The world's entities folder. | No |
| `--query <filter-query>` | The filter query to use to delete the chunks. | Yes if `--input` is not set, otherwise No |
| `--selection <csv-file>` | The csv-file to load a selection from. | Yes if `--query` is not set, otherwise No |

### Mode: Change NBT

| Parameter | Description | Mandatory |
| --------- | ----------- | :-------: |
| `--region <directory>` | The world's region folder in which NBT values should be changed. | Yes |
| `--poi <directory>` | The world's poi folder. | No |
| `--entities <directory>` | The world's entities folder. | No |
| `--fields <values>` | The values to be changed. | Yes |
| `--selection <csv-file>` | The csv-file to load a selection from. | No |
| `--force` | Whether the value should be created if the key doesn't exist. | No, default `false` |

### Mode: Cache images

**Notice**
This requires a working JavaFX installation.

| Parameter | Description | Mandatory |
| --------- | ----------- | :-------: |
| `--region <directory>` | The world to create cache images from. | Yes |
| `--output <directory>` | Where the cache files will be saved. | Yes |
| `--zoom-level <1\|2\|4\|8>` | The zoom level for which to generate the images. | No, generates images for all zoom levels if not specified |

### Mode: Generate image

**Notice**
This requires a working JavaFX installation

| Parameter | Description | Mandatory |
| --------- | ----------- | :-------: |
| `--region <directory>` | The world to create cache images from. | Yes |
| `--output <png-file>` | Where the generated image will be saved. | Yes |
| `--selection <csv-file>` | The csv-file to a load a selection from. | Yes |

### Configuration parameters

These parameters can be used in combination with all modes.

| Parameter | Description | Mandatory |
| --------- | ----------- | :-------: |
| `--debug` | Enables debug messages. | No |
| `--process-threads <number>` | The amounts of Threads to be used for processing data. | No, default is the `amount of processor cores - 2`, minimum `1` |
| `--write-threads <number>` | The amount of Threads to be used for writing data to disk. | No, default ìs the `amount of processor cores`, maximum `4` |
| `--max-loaded-files <number>` | The maximum amount of simultaneously loaded files. | No, default is the `maximum heap size in GB * 2`, minimum `1` |

## Filter query

A filter query is a text representation of the chunk filter that can be created in the UI of the program. It is
shown in the text field below the query editor of the Chunk filter tool.
Example:
```
--query "xPos >= 10 AND xPos <= 20 AND Palette contains \"sand,water\""
```
This will select all chunks that contain sand and water blocks and their x-position ranges from 10 to 20.
As shown, double quotes (") must be escaped with a backslash.

Groups are represented with a pair of parentheses (`(...)`). As with the chunk filter, logical operators are
evaluated from left to right, and `AND` has a higher precedence than `OR`. In other words, `a AND b OR c AND d AND
e` is the same as `(a AND b) OR (c AND d AND e)`. It differs from `c AND d AND e OR a AND b` not by the result, but
by the sequence of tests performed due to [short-circuiting](https://en.wikipedia.org/wiki/Short-circuit_evaluation).

## Change values

The query for changing NBT values in chunks looks slightly different to the filter query. It is a comma (,)
separated list of assignments.
Example:
```
--filter "LightPopulated = 1, Status = empty"
```
This will set the field "LightPopulated" to "1" and "Status" to "empty". Just like the filter query, the query to
change values is printed to the console when using the UI in debug mode.
