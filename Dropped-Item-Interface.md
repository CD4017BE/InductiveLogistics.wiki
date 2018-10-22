The **Dropped Item Interface** provides a virtual inventory that represents the items laying around in a specified area in front of the device.

This virtual inventory is not accessible via a GUI but by machines interacting with the block.  
It contains one slot for each item entity to provide access to their content, plus one empty slot at the end that allows dropping more items into the area. When devices take out or put items into these slots, the corresponding item entity's content is adjusted accordingly (letting them de-spawn immediately when they get completely empty).

The dimensions of the operating area and the position where new items are dropped can be configured in the block's GUI.  
Note: Unlike with regular Droppers, these dropped items have no random motion applied so they'll fall straight down.

## Config Settings
The following properties can be tweaked via config:
- `drop_interface_range` defines the maximum size of the area in blocks away from the device, default is 15. _With a range of `R` you can set up an area up to `2R+1` blocks wide, `2R+1` blocks high and `R` blocks deep._
- `drop_interface_tick` defines the interval in game-ticks, in which the area is rescanned for new items, default is 10 ticks (0.5 seconds).
- `drop_interface_slots` specifies, up to what total slot count new empty slots are spawned in immediately when the previous one was filled with an item, default is 5. When the inventory already has more slots than that, then new empty slots are only added during the next rescan. This is to prevent unwanted mass-dumping of items that could potentially become a lag hazard for servers.