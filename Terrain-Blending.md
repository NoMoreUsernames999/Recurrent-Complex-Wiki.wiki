### Prerequisite Knowledge

**Required:**\
[Items & Blocks](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Items-&-Blocks).\
[Building A Structure In Depth](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Building-A-Structure-In-Depth).\
[WorldEdit](https://youtube.com/playlist?list=PLnpFYogdx9GVqaJGlovgxkSsgKUkArrmB&si=dK5oPbVSKqt3iVuk). Including brushes (masking, spheres, and smoothing) and basic editing (area selection, replacing, and filling).

# Blending Basics

So what is the purpose of terrain blending? Terrain blending makes structures look more natural by integrating them into the terrain, instead of the default behavior which often ends up causing structures to float. Take the following example:\
<img src="" alt="House example" width="640" height="360">\
As you can see, without blending, structures look pretty ugly. One basic method of blending was covered in the Building A Structure In Depth page, but now we'll go into detail. Terrain blending largely relies on transformer blocks, namely the "natural ground" and "blank space" blocks. But just placing a slab of natural ground on the bottom of your structure doesn't always have the best results. Using a combination of transformer blocks, vanilla terrain blocks, and even custom transformers, can help increase the natural look of your structure. The idea is to have a section of terrain below your structure that will become a stand in for missing terrain on very uneven ground, and using negative space tapering to gradually carve out blocks around your building so that it doesn't create ugly right angles in surrounding terrain and trees. In fact, for fancier rules, you have an additional 16 generic transformer blocks that can be included in your structure. A basic example is shown at the end of this page, but for an in depth look at transformers, see the [Transformers](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Transformers) page.\
(Note: These blocks only trigger their transformations upon generation. If you want to edit them, use the RC `/#import` command. If you want to test them out, use the RC `/#gen` command). 

# Terrain Blending

There are several methods you can use to terrain blend your structures. Which one is dependent on the type and size of your structure, as well as the terrain/ biomes it's going to generate in. There are also two types of "air blending," which is used on the portion above ground, and includes tapering and full encasement (replacing every air block outside your building with the quick and easy "natural" RC command).\
(Note: The examples shown here all use air tapering).

### Air Tapering

