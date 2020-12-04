# Adding Gifts
Gifts can be added using the following JSON format located in `data/<modid>/presents/gifts.json`:
```json
{
  "entries": [
    {
      "k": "<wrapped_present_object>",
      "v": "<weighted_element_object>"
    }
  ]
}
```
Here is a complete breakdown of the JSON:

(Compound) The base object
 - (Boolean) **replace**: An optional tag when true removes all currently entered entries before adding the ones listed in this file. If false, will append to the current list of gifts. Defaults to false.
 - (List) **entries**: A list of key-value pairs that holds a wrapped present object and its weight.
   - (Compound) An object holding the key-value pair.
     - (String/Compound) **k**: Holds either a string pointing to the wrapped present object or the wrapped present object itself. The string written in `namespace:path` points to `data/<namespace>/presents/wrapped/<path>.json`. The object breakdowns can be found below.
     - (Compound) **v**: Holds a compound containing the weighted information pertaining to the specific entry.
       - (Integer) **weight**: Specifies a weight the present should have when opening. The probability of whether this will be selected is the specified weight over the sum of all weights in all `gifts.json` files.
       - (Double) **min**: An optional that specifies a minimum niceness needed to add this element to the pool of potential presents. Defaults to negative infinity.
       - (Double) **max**: An optional that specifies a maximum niceness that will remove the element from the pool of potential presents if above. Defaults to positive infinity.

## Wrapped Present Breakdowns

A wrapped present essentially breaks down into this simple object:
```json
{
  "type": "<present_registry_name>",
  "config": "<configuration_element>"
}
```

The **type** refers to a registered present. The ones this mod will add will be listed below. The **config** is the wrapper around the present which changes its type based on the specific present. What will be listed below is a type and then the JSON format of the configuration block.

### `naughtyornice:loot_table`

(Compound) The base object
 - (String) **name**: Points to the location of the associated loot table as represented in vanilla.
 - (Integer) **size**: The size of the temporary inventory to generate the loot table for. Defaults to 1.
 - (String) **loot_spawn_location**: An enum that determines how the loot will generate in the world. If `ground`, it will spawn the corresponding inventory into item stacks on the ground. If `inventory`, it will attempt to fill the player inventory with the generated contents and spawn the rest that do not fit. If `random_ground`, or `random_inventory`, it will generate a random amount of items in the specified location. If `book_ground` or `book_inventory`, it will generate a book filled with random information from `books.json`.

### `naughtyornice:entity`

(List) A list holding objects.
 - (Compound) The associated held object.
   - (String) **type**: Grabs the `EntityType` of the specified registry name.
   - (Double List) **position**: Holds a list of three doubles that represents the x, y, and z relative position from the spawned present location. 
   - (Float) **yaw**: Holds the yaw of the entity. Defaults to the current entity yaw.
   - (Float) **pitch**: Holds the pitch of the entity. Defaults to the current entity pitch.
   - (Boolean) **use_world_height**: Determines whether or not the y value should correspond to the world height map when spawning. Defaults to true.
   - (Compound) **nbt**: Additional nbt data for the specific entity. If not present, defaults to a new `CompoundNBT`. Player information can be referred to using `${player.name}` or `${player.uuid}`.

### `naughtyornice:structure`

(Compound) The base object
 - (String) **name**: The location of the structure nbt as represented in vanilla.
 - (Compound) **player_position**: An optional compound that when present, sets the player location relative to the structure start spawn location.
   - (Double List) **position**: Holds a list of three doubles that represents the x, y, and z relative position from the spawned present location. 
   - (Float) **yaw**: Holds the yaw of the entity. Defaults to the current entity yaw.
   - (Float) **pitch**: Holds the pitch of the entity. Defaults to the current entity pitch.
   - (Boolean) **use_world_height**: Determines whether or not the y value should correspond to the world height map when spawning. Defaults to true.
 - (Integer List) **offset**: An optional that represents an offset to spawn the structure at relative to the present position. Represented in an x, y, and z value.
 - (String) **mirror**: An optional that determines whether the structure should be mirrored. Defaults to no mirroring. Can either be `none`, `left_right`, or `front_back`.
 - (String) **rotation**: An optional that determines whether the structure should be rotated. Defaults to no rotation. Can either be `none`, `clockwise_90`, `clockwise_180`, `counterclockwise_90`.
 - (Boolean) **ignore_entities**: If true, entities will not be generated in the structure. Defaults to false.
 - (String/Compound) **processors**: A processor list as represented by vanilla in its registry object form or its qualified registry name pointing to the object. Defaults to `minecraft:empty`.

### `naughtyornice:jigsaw`

(Compound) The base object
 - (String) **start_pool**: The location of the start pool jigsaw JSON as represented in vanilla.
 - (Integer) **size**: The number of recursive times a jigsaw can generate another, must be between 0 and 255.
 - (Compound) **player_position**: An optional compound that when present, sets the player location relative to the structure start spawn location.
   - (Double List) **position**: Holds a list of three doubles that represents the x, y, and z relative position from the spawned present location. 
   - (Float) **yaw**: Holds the yaw of the entity. Defaults to the current entity yaw.
   - (Float) **pitch**: Holds the pitch of the entity. Defaults to the current entity pitch.
   - (Boolean) **use_world_height**: Determines whether or not the y value should correspond to the world height map when spawning. Defaults to true.
 - (Integer List) **offset**: An optional that represents an offset to spawn the structure at relative to the present position. Represented in an x, y, and z value.
 - (Boolean) **intersecting_jigsaw_pieces**: Allows jigsaw pieces to intersect. Defaults to true.
 - (Boolean) **place_world_height**: Places the structure at the world height instead of the relative present position height. Defaults to false.

### `naughtyornice:player_nbt`

(Compound) The nbt data to add or change about the player. Any data not specified or modified will remain the same.

### `naughtyornice:command`

(String) A command to execute as the player at the player position. The original command source is still the server. Prefixed by `execute as <player_name> at <player_name> run <command_config>`. Player information can be referred to using `${player.name}` or `${player.uuid}`.

### `naughtyornice:multi_chance`

(List) A list of key-value pair objects for a wrapped present to a chance double.
 - (Compound) The associated held object.
   - (String/Compound) **k**: The associated wrapped present object or registry name based on the given location. These can encompass any of the presents listed above.
   - (Double) **v**: A chance of this wrapped present executing between 0 and 1.