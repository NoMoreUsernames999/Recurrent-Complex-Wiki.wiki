### Prerequisite Knowledge

**Required:**\
[Items & Blocks](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Items-&-Blocks).\
[Building A Structure In Depth](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Building-A-Structure-In-Depth).\
[Expressions & Generation Logic](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Expressions-&-Generation-Logic).\
[Structure Script Block](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Structure-Script-Block).\
[Structure Lists](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Structure-Types#).

# Dynamic Structure Basics

Generating a single structure through a script block was covered in the Structure Script Block page. Dynamic structures takes this a step further by using structure lists instead of a single structure in simple mode. The idea is to take a structure and segment it, with each section given its own structure pool. You can either do this in a fixed shape, such as a castle having different interiors; Or a dynamic shape, such as a space station having different layouts (sort of like the random layouts of mazes, but on a simpler and smaller scale). Note that with dynamic structures, you'll rarely ever want the structure blocks set to random facing so that things line up properly. 

# Planning A Dynamic Structure

Since everything has to line up perfectly, you'll need to plan out the design, layout, and shape of your structure and its sections before you start building. You'll need to build your segments in a way that the different variants all line up properly with the sections they're connecting to, and you'll need to remember to make sure you segments don't exceed their bounds and carve into nearby portions. This also means checking to see all your sections fit when generated and you're not accidentally chaining segments that loop around and carve into your structure. Take lots of measurements and do a lot of testing.  

# Building Your Structure

The easiest way to make sure you segments line up is by using segment slices to build off of:\
<img src="" alt="Segment example" width="640" height="360">\
Here you can see that the portion of the structure which connects to the next one has been sliced out in a 1 block width (this can be done vertically or horizontally). Any contact between the two sections that isn't against two walls should build off of these slices. This ensures that both sections have this slice and line up perfectly when generated. You might also find it easier to build your structure in its entirety and then use world edit to cut out the portions you plan on making dynamic. Make sure you're still building with sectioning in mind. Keeping parts of your build adjacent to the edge of a section simpler in design will help with matching up the sections. In this example I've made a castle that I then cut out portions of and then made slices to base further variants on:\
<img src="" alt="Castle example" width="640" height="360">\
<img src="" alt="Cut out example" width="640" height="360">\
<img src="" alt="Castle segment example" width="640" height="360">

Having a mod which allows measuring block distances (e.g bibliocraft's tape measure) can help in designing your segments.\
So far the examples shown have used a fixed layout, where the locations of segments are constant. These are best used for compact builds where you're sectioning off portions of a single building or structure where the location of segments can't change, such as the castle. The second type of dynamic structure is one where the structure branches out more and can have a varying layout. One example of this is a space station:\
<img src="" alt="Station example" width="640" height="360">\
Each box here represents an individual structure, with L1 marking the parent. They are colour coded to show which ones belong to the same structure pool. Each blue dot represents a structure block. Unlike with the previous example where each section needs its own pool, here you can have them in multiple locations because there is far more open space, and the segments where the "station modules" would connect can be made into vary simple corridors that match across all the structures. This allows for adding things like bends or junctions that can dynamically change the orientation of further sections. Each section can have their own structure blocks that will immediately trigger the generation of the next section, and the direction this happens in is randomized based on the structures available in the pool. In this blueprint we have an example segment off to the side that if substituted would generate the left end bit of the station outwards in a T. Since we don't want the generation to go on forever, sections immediately adjacent to where we'd want the structure to stop generating should have pools that generate "end" segments, which would be structures without a structure block inside them. Here, red marks structures with structure blocks that pull from generation pools of segments that also have structure blocks within them, triggering further generation. Green marks structures with structure blocks that only pull from pools that generate end segments. And blue are end segments without structure blocks inside them. 

# Terrain Conforming Dynamic Structures

The third type of dynamic structure are those that conform to the terrain. Because structure blocks strictly determine the Y level of the structure they're generating, they are unable to use Placers. In uneven terrain, such as the side of hills, this will result in floating structures if dynamic structures are allowed to generate there. You can, however, cause your dynamic structure to conform to the terrain if you use commands in the script instead. This will obviously mean that your segments can't connect to each other due to unpredictable heights, and so is more for structures which generate as clusters of features, such as a collection of houses, pieces of a ruin, a moon base with separate habitats, pieces of a crashed plane, etc. 

To utilize this method, you'll need a single structure block in your parents structure using the Multiple script type. Then within this window, add a Command script type for each structure you want to generate.\
<img src="" alt="Script multiple example" width="640" height="360">\
Then within each of these Command windows, add a vanilla command entry to execute for each building variant you want at a specific spot. Since we don't have access to structure pools here, this will function as your pool. Within each of the command boxes you'll need to add the RC generation command `/#gen structureName ~X ~Z`. X and Z will use the relative position function to place the structures around your parent. If you want to adjust generation weights, simply change the weight of the individual command.\
The actual structures that you're pointing to with these are exported as regular structures that generate using the natural generation type, which allows them to use the Placer, and have `false` in the world expression box:\
<img src="" alt="False example" width="640" height="360">\
This prevents the structure from generating naturally, so it only appears in this dynamic structure cluster (gen command forces generation and ignores these checks). Your parent will now generate and trigger each Command script listed in the Multiple script, and which command is chosen for each entry will be randomized from the list of vanilla commands based on their weights.

This method could even be combined with one of the above ones to make each segment generate its own child structures, making each piece dynamic too. And of course, since none of these sections are connected to each other, you can enable them to be rotatable. 

# Examples 

For examples of creating some of the dynamic structures listed in this page, go [here (fill in link)]().