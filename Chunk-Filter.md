MCA Selector contains a powerful tool to delete or export chunks and regions by conditions like the data
version, the time it was last updated, how much time players have spent in this chunk and some more. Multiple of
these conditions can be used to create a very specific query describing what chunks and regions should be deleted,
exported or selected.

<p align="center">
  <img src="/Querz/mcaselector/wiki/images/Chunk%20Filter/filter_chunks.png" alt="MCA Selector window showing the chunk 
filter">
</p>

---

## Filter types

Because the conditions use internal values used by Minecraft, the following table gives a brief explanation on what
they do:

| Condition | Type | Description |
| --------- | ----- | ----------- |
| Group | - | Groups multiple conditions. |
| Not Group | - | A negated group. |
| DataVersion | int | The DataVersion tag of the chunk. 100-1343 for 1.12.2 and below, 1444 for 1.13 snapshots and above. |
| InhabitedTime | long | The total amount of time in game-ticks players have spent in that chunk. 1 second is ~20 ticks. Also accepts a duration string such as `1 year 2 months 3 days 4 hours 5 minutes 6 seconds`. |
| Timestamp | int | The time a chunk was last saved in epoch seconds. Also accepts a timestamp in the `yyyy-MM-dd HH-mm-ss`-format such as `2018-01-02 15:03:04`. If the time is omitted, it will default to `00:00:00`. |
| LastUpdate | long | The time a chunk was last saved in ticks since world creation. 1 second is ~20 ticks. Also accepts a duration string such as `1 year 2 months 3 days 4 hours 5 minutes 6 seconds`. |
| xPos | int | The location of the chunk on the x-axis in chunk coordinates. |
| zPos | int | The location of the chunk on the z-axis in chunk coordinates. |
| Palette | String | A list of comma (,) separated 1.13 block names. The block names will be converted to block ids for chunks with DataVersion 1343 or below. The validation of block names can be skipped by writing them in single quotes ('). Example: `sand,'new_block',gravel`.|
| Status | String | The status of the chunk generation. Only recognized by Minecraft 1.13+ (DataVersion 1444+) |
| LightPopulated | byte | Whether the light levels for the chunk have been calculated. If this is set to 0, converting a world from 1.12.x to 1.13 will omit that chunk. Allowed values are `0` and `1`. |
| Biome | String/int | One or multiple biome names and IDs, separated by comma (,). For a reference of biome names and IDs, have a look at the [Wiki](https://minecraft.gamepedia.com/Java_Edition_data_values#Biomes). Custom biomes can be specified by using single quotes (') around a biome ID. |
| Entities | String | One or multiple entity names, separated by comma (,). For a reference of entity names, have a look at the [Wiki](https://minecraft.gamepedia.com/Java_Edition_data_values#Entities). Custom entities are supported, though they must be declared in single quotes (') and with their namespace id. |
| Structures | String | One or multiple structure names, separated by comma (,). A list of all valid structure names can be found [here](https://github.com/Querz/mcaselector/blob/master/src/main/resources/mapping/all_structures.txt). Custom structures are supported, though they must be declared in single quotes ('). |
| #Entities | int | The total amount of entities in that chunk. |
| #TileEntities | int | The total amount of tile entities in that chunk. |

Fields that allow multiple comma separated values act the same as multiple consecutive filters of the same type with
single values connected with the `AND` operator.

---

## Filter string

A string representation of the query is printed in a text field below the query editor. When entering a query into
this field directly, press `Enter` to parse it into the query editor.

## Options



**Notice**
Running the query will check the `.mca`-file's name first if the query would even apply to any chunk in this file
using the xPos and zPos conditions, as long as the query is built in a way that allows doing this.