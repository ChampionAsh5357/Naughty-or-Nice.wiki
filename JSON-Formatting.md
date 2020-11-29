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
### `naughtyornice:entity`
### `naughtyornice:structure`
### `naughtyornice:jigsaw`
### `naughtyornice:player_nbt`
### `naughtyornice:command`
### `naughtyornice:multi_chance`