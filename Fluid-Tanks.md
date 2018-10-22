**Fluid Tanks** store fluids and come in 8 different [size variants](#config-settings). They are also useful for automating [filling and emptying of fluid containers](#fluid-container-automation).

They keep their contents when broken and their item form acts as fluid container too, so it can be filled and drained in machines and other tanks.

## Fluid access behavior
Fluids can be pumped in and extracted out from any side, however these tanks will also actively try to push out their content through the bottom side into an adjacent fluid-inventory.  
This makes it possible to stack multiple of these tanks on top of each other and use them effectively as a larger tank (pumping fluids into the top tank and draining from the bottom).

The tank's content can also be locked to the currently contained fluid type by activating the lock-mode (small button on bottom left of the fluid gauge). If it is then drained empty, it will still keep the fluid type so no other type of fluid can be pumped in.

## Fluid container automation
Each tank has an inventory with a single slot for fluid containers, which is accessible to external machinery through any side of the block.

Depending on the tanks operation mode (big button on the right of the slot), fluid containers put into this slot are either filled from the tank's contents or drained into the tank.  
Note: It can fill and drain whole stacks at once.

To make automation easier, there is an automation assist mode (small button on the left of the slot): When enabled, the slot won't allow items to be stacked higher than 1 and it won't allow fluid containers to be pulled out before they are completely filled/emptied.

## Comparator Signal
Fluid Tanks provide a signal to comparators that represents the fill state of the Tank relative to its capacity. This signal becomes 0 **only** when the Tank is completely empty and 15 **only** when its completely full.

# Config Settings
The following properties can be tweaked via config:
- `tank_caps` is an array that specifies the capacity (in mB) for each of the 8 different Fluid Tanks, default is:
    - **tiny**: 1 B (1000 mB)
    - **small**: 8 B
    - **normal**: 64 B
    - **large**: 512 B
    - **huge**: 4 096 B
    - **extreme**: 32 768 B
    - **hyper**: 262 144 B
    - **ultimate**: 2 097 152 B

Note: Due to technical limitations the maximum possible capacity is 2 147 483,647 Buckets.