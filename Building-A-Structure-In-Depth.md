### Prerequisite Knowledge

**Required:**\
[Items & Blocks](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Items-&-Blocks).\
**Optional:**\
[Expressions & Generation Logic](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Expressions-&-Generation-Logic).\
[Loot Generation](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Chests-&-Loot-Generation).

# Structure Planning & Limitations 

The first step to creating proper structures is planning. You need to know how big you plan on making your structure, and what shape it will take. Since a structure needs to have an arbitrary size in which everything must fit, you should do some outlining to get a rough idea and then mark the bounds of the structure you want to build. 

Keep in mind that whatever the bounds of the actual building itself, you will have several additional blocks stretching in each direction to account for terrain smoothing. To keep everything clean, it is often better to build your structure in a super flat world floating above the ground. Make sure you raise it enough to account for the planned ground blocks that will be underneath it.\
It is beneficial to keep such build worlds and label each structure, so that you always have a backup. 

The easiest structure shapes to build are cuboid, but this isn't always the most interesting. A structure's shape, however, is limited to a rectangular prism of any shape, which means that longer structures will have a harder time generating due to spreading across larger areas of terrain (whuch might not always fit). There is also the consideration of performance, where larger structures stretch across more chunks. Where possible, it is best to make structures taller rather than wider, and to avoid shapes which are too long.\
Should you wish to have irregular shapes other than rectangular prisms, this is possible with [structure script blocks](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Structure-Script-Block), though it does have certain limitations.  

The last thing to consider is performance with block count. The larger a structure is, the more resource intensive it will be to generate, with extremely large ones causing temporary world freezes. What the threshold is will highly depend on the Modpack's number and type of worldgen related mods, and the computer's CPU. But as a rough reference, a medium sized modpack with few worldgen mods on an Intel i5-9600K (running 4.2Ghz) would freeze for 5-8 seconds when generating a structure of 186k blocks, and about 3 seconds for one with 88k blocks. You can do some quick math by multiplying the planned bounds of your structure (width, height, & length) to find the block count. Not catastrophic, but you definitely don't want structures of this size to be common, especially on a server. Pre generating will help with this.

Note: A side effect of how structure gen works; block updates aren't triggered, which means blocks with Redstone activation states such as levers, redstone blocks, and redstone torches, will not send signals even when "on" until updated. If you have redstone in your structure, they will need to be player activated.

# Building Proper Structures 

# Frequency Categories 

Frequency Categories are used to enforce spacing between structures and determines the frequency at which they generate (this is different from weight. Weight simply decides *which* structure generates when valid, while frequency dictates *how often* they generate). These values are measured in chunks.

More rare structures should be assigned to rarer frequencies so you don't have good loot structures everywhere. It's also a good idea to assign larger structures to these so they generate less often. In addition to the spacing enforced on all structures in a frequency category, each category also has a "minimum structure instance separation distance." What this means is that if a given structure, let's say SunkenTower, has just generated; that structure will be prevented from generating again until the selection distance is reached to ensure identical structures don't appear frequently next to each other. So if you don't have enough structures in a generation category (such as when disabling the default RC ones), structures from that category will actually generate even *less* often because RC will run out of unique structures to generate before the minimum separation distance for the last few generated structures has been fulfilled.\
You can use the `/#write` command to print a frequency category Json to view these values. It also possible to create your own frequency categories or edit existing ones by using these files. See [Custom Frequency Categories](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Custom-Generation-Categories) for more. 

# Placer In Depth