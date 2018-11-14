The **Portable Inventory Remote Access** is a portable interface device that lets you access the contents of an arbitrary (item-)inventory from anywhere, even other dimensions.

By sneak-right-clicking this tool against a block, it gets linked to the (machine accessible) item-inventory that block offers on the side you clicked on (if the block has one). Right-clicking the tool in the air will then open a GUI that offers access to this inventory (as long as the linked block's chunk is loaded in the game).

## Automatic item transfer
The two filter slots in the tool's GUI allow automatic transfer of items from your inventory to the linked block's inventory and the other way around. When a [Pipe Item Filter](Pipe-Filters) is inserted and turned on (click on arrow), the tool will automatically transfer items according to the filter's configuration.

The filter thereby works as if it was attached to an Extraction/Injection Pipe connected to your inventory. This essentially means, that functions like [stock-keeping](Pipe-Filters#stock-keeping) always apply to the contents of your inventory rather than that of the linked block.

## Uses
This tool is mainly useful for three things:
- Serving as kind of universal Wireless Access Terminal to certain mass item storage blocks (like Item Buffers, AE-Interfaces, Drawer-Controllers or other "big chests").
- Automatic player inventory management, such as supplying building materials and equipment (the filter's stock-keeping function is especially useful for this) or sending ores and excess cobble/dirt during a mining tour directly to processing systems for example.
- Inventory "debugging", as it can show the contents and structure of inventories that might otherwise not be accessible through a GUI, which might be helpful when designing certain automation setups.