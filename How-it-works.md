d3_tooltips opens the 'Diablo III.exe' process and scans its 32 bits virtual memory from 0x06000000 to 0x30000000. It uses the VirtualQueryEx Microsoft API function to retrieve information about a range of pages.

d3_tooltips reads the memory and tries to locate data structures I call tooltips:

![ToolTip](http://img15.hostingpics.net/pics/346612tooltip.png)

Tooltip structure begins with an 8 bytes hash, followed by the path of the tooltip. (Actualy the structure beginning is before, but I don't care). 0x210 bytes after, another 8 bytes hash correcponding to the parent's tooltip hash is expexted. Those two patterns help to identify the tooltip when searching for an item name or it's durability. Then, to ensure that the structure is a tooltip, a particular value (0x600DF00D) will be checked at given offsets (0x458, 0x490, 0xAD8, 0xB10, 0xB60, 0xBB0). Because it is not enough, a 24 bytes value is expected at offset 0xBEC. When all expectations are fulfilled, the value at offset 0xA98 should be the string pointeur we are desperatly looking for. So it saves that pointer and go further.

At the end of the memory scan, d3_tooltips checks that all required tooltips have been found, and register a global shortcut so the user can trigger the capture in game.

For each shorcut events received, the target of the previously saved string pointer is captured, but that is not enough.
 
Let's take an example. My mouse hovers over a sword with 35 durability. The durability tooltip creates a new string 'durability : 35/35'.  Then my mouse hovers over a potion which has no durability, but the durability tooltip keeps pointing at 'durability : 35/35'. For efficienty reasons, the string will not be cleared, only a flag would say if the tooltip is active/visible/rendered or not. That flag is 0x5DC bytes before the string pointer.