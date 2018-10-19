**Pipe Filters** can be attached to the different types of [Basic Pipes](Basic-Pipes) (except Transport Pipes) as well as to their corresponding connectors on [Advanced Universal Pipes](Advanced-Universal-Pipes). Item Pipe Filters are also used in the [Portable Inventory Remote Access](Portable-Inventory-Remote-Access).

There are currently 5 different types of Pipe Filters that discriminate resources based on different properties:
- basic `Pipe Item-Filter` checks whether an item matches with a list of specific items. _(Item Pipes only)_
- basic `Pipe Fluid-Filter` checks whether an item matches with a list of specific fluids. _(Fluid Pipes only)_
- `Pipe Item-Content-Filter` checks whether an item has a certain amount durability left or a certain amount energy or fluid stored inside. _(Item Pipes only)_
- `Pipe Name/ID-Filter` checks whether a resource matches a certain name pattern. _(both Item & Fluid)_
- `Pipe Quantity-Filter` provides special control over the amount of resource to be transfered. _(both Item & Fluid)_ 

All filters have some settings in common, that are: [redstone control](#redstone-control), [blocking mode](#blocking-mode) and [connector priority](Advanced-Universal-Pipes#connector-priorities).

## Redstone Control
This setting allows disabling the pipe that has this filter attached based on the Redstone signal the block receives.  
Disabling a pipe this way means it won't exchange any resources with neighboring inventories anymore. Transfer within the pipe network it is connected to, is not affected however.

## Blocking Mode
This setting is typically called `keep matching resources here` when enabled and `send further if can't insert` when disabled. It controls how pipes should handle the case where a resource matches the filter but for whatever reason can't be (fully) inserted into the connected inventory.

Normally in such a situation `Injection Pipes` would just pass the resource on to the next pipe down the line. But if blocking is enabled, it would instead hold it in place and later try to insert it again (until insertion eventually succeeds). So blocking essentially guarantees that matching resources will never get any further than to this pipe.