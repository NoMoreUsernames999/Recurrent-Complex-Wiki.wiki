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

Getting structures to generate seamlessly with the terrain is one of the best aesthetic additions you can make, and significantly improves the quality of your structures. This can be achieved using the various transformer blocks as well as properly shaped foundations. To make a structure look natural, you'll want to avoid right angles and sharp transitions. Whatever foundation you created for your structure, you'll want to remove the corners to create a roughly circular shape, and then gradually expand and then retract it with several layers downward to form a short of squished sphere/ blob of blocks beneath it. Such foundation shapes create the smoothest integration with surrounding terrain. You'll also want to fill in any air blocks on the outside of the building with negative space blocks to prevent air blocks carving out weird cuboid shapes in the surrounding terrain trees when it generates.\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/blend_house_example.png" alt="Smoothed foundation" width="630" height="360">\
Filling a selected structure space with negative space automatically can be done with the `/#natural space` command. If you don't want things like trees and nearby terrain getting too close to your structure, you can remove the negative space blocks closest to it to create an air buffer. Tapering these outwards gives a more natural look and prevents sharp angles. This is covered in more detail in [Terrain Blending](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Terrain-Blending).

On smaller structures, a simpler foundation of natural ground blocks also works.\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/house_floor_example.png" alt="Ground foundation" width="630" height="360">\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/house_floor_gen.png" alt="Ground foundation" width="630" height="360">\
This can be automated with the `/#natural floor` command, which will place natural ground on the underside of your structure. `/#natural smart` is also an alternative for both situations, as it will intelligently attempt to fill both negative space and natural ground (it usually succeeds).  

Once all the blocks are set up, you can export the structure and configure your generation settings. To save time, it's beneficial to create dummy structures that you save to the "inactive" folder to create generation rule templates. By setting up rules you often use ahead of time, you can export using your dummy structure's name (e.g `/#export commonSurfaceTemplate`), and then save it under a different name to create a new structure file. Your "template" will remain untouched.

Note that when exporting, any mobs/ entities inside your structure will get exported with it. while useful, this may not always be intentional, so you can set your world to peaceful to ensure all hostile mobs are removed.\
Another thing to keep in mind is that while horizontally increasing structure size can have a performance impact due to spreading your structure out into several chunks, extending vertically doesn't matter as much because a chunk is saved as an entire vertical column from Y0-256, so you can get away with larger vertical structures than comparable horizontally distributed structures.   

# Frequency Categories 

Frequency Categories are used to enforce spacing between structures and determines the frequency at which they generate (this is different from weight. Weight simply decides *which* structure generates when valid, while frequency dictates *how often* they generate). These values are measured in chunks.

More rare structures should be assigned to rarer frequencies so you don't have good loot structures everywhere. It's also a good idea to assign larger structures to these so they generate less often. In addition to the spacing enforced on all structures in a frequency category, each category also has a "minimum structure instance separation distance." What this means is that if a given structure, let's say SunkenTower, has just generated; that structure will be prevented from generating again until the selection distance is reached to ensure identical structures don't appear frequently next to each other. So if you don't have enough structures in a generation category (such as when disabling the default RC ones), structures from that category will actually generate even *less* often because RC will run out of unique structures to generate before the minimum separation distance for the last few generated structures has been fulfilled.

You can use the `/#write natural_generation_category <type>` command to print a frequency category Json to view these values. It also possible to create your own frequency categories or edit existing ones by using these files. See [Custom Frequency Categories](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Custom-Generation-Categories) for more. 

# Placer In Depth

The placer is used to determine how exactly your structure generates. For structures using fancier foundations, using the baseline is a must. You'll want to make this value equal to the number of blocks underneath the building/ that are meant to be buried upon generation. You can use the expression box below it to determine which blocks the baseline is evaluated on, e.g for structures that have irregular bottoms.   

When it comes to determining your placer rules, there are several presets you can base off of for common generation types to save time. Should you wish to make your own, set your preset to "clear" and then start adding your own rules. There are two rule categories, "limit" and "match."\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/placer_window.png" alt="Placer window" width="630" height="360">\
Limit is essentially how your structure is placed, and Match is the restrictions for placing it. If the Match rules aren't matched, then the structure is prevented from generating. 

The Matcher takes a positioned block expression (Ensure) and a block expression (Sources). E.g the default surface placer preset's Ensure of `!is:liquid` and Sources `!air` will prevent the structure from generating on water or where there isn't solid ground.\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/placer_window_b.png" alt="Placer window" width="630" height="360">\
You can also have multiple Matchers for the same structure, which is where the Priority slider comes in. Higher priorities will give more weight to a given matcher set. This is used in conjunction with the Conformity slider in deciding if a given matcher is used. Higher Conformity values will force the terrain to more perfectly match the generation rules for the spawn point to be valid. E.g a Conformity of 1.00 on a matcher that prevents generation over water would block it if any water is detected at all. A conformity of 0.5 would allow partial generation over water. When a location's conformity is lower than the structure's required conformity, other Matchers may be chosen. However, if the priority is higher for this theoretical Matcher, then it will be chosen anyway even if the conformity value is lower than the other Matchers present (*citation needed*).      

Limit decides how the structure is positioned in the world. A sort of "commands" is used in Limit, and are evaluated top to bottom, so the order does matter.\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/placer_window_r.png" alt="Placer window" width="630" height="360">\
Each command is essentially a calculation that moves a number of blocks, and can have an "acceptance rate." This determines if the distance moved is a valid generation point or not. Values over 1.0 are considered valid, and values of 0.0 are used when positioning the placer. For example, using a move command with an acceptance of 1.0 would designate that Y range as valid generation points (higher values would give priorities to a given range if using multiple acceptable ranges). The different command types are:
* **Dynamic Move:** Used to move up or down an amount based on the structure's height. Used for fine tuning, e.g ensuring a structure doesn't generate too close to the world height limit (moving the placer to world height, then dynamic move down), or generates just below the surface (surface finder, and then dynamic move down). 
* **Dynamic Position:** Used to find world positions such as world height or bedrock. These are always used at the beginning of a Limit sequence to set an initial position to move from. 
* **Finder:** This moves the placer based on an expression set. E.g after moving to world height you could move downwards until you find a solid block that isn't sand, allowing you to place your structure on the surface in normal biomes or half buried in desert biomes. You could also use it to place structures on cave surfaces by dynamic positioning at bedrock and moving up until it detects air, and then another rule to move up until it detects stone. There is also a **Surface Finder** command that is a Finder which prefills the necessary expressions for a generic surface finder, due to frequency of use.
* **Move:** Moves the placer a set number of blocks (use negative numbers to move down). Used in conjunction with positional commands to, for example, generate floating structures. 

### Examples:

