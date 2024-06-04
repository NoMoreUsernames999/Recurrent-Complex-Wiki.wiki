### Prerequisite Knowledge

**Required:**\
[Items & Blocks](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Items-&-Blocks)\
[Building A Structure In Depth](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Building-A-Structure-In-Depth)\
**Optional:**\
[Expressions & Generation Logic](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Expressions-&-Generation-Logic)\
[Terrain Blending](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Terrain-Blending)\
[WorldEdit](https://youtube.com/playlist?list=PLnpFYogdx9GVqaJGlovgxkSsgKUkArrmB&si=dK5oPbVSKqt3iVuk). Including brushes (masking, spheres, and smoothing) and basic editing (area selection, replacing, and filling).

# Building A Basic Structure

This is a step by step guide with images on how to build a basic structure that properly blends into the terrain. Reading the optional pages is recommended to understand the concepts used in this guide, but not technically required. This guide shows the how, while the prereq pages explain the why. This guide requires that you have [WorldEdit](https://www.curseforge.com/minecraft/mc-mods/worldedit/files/all?page=1&pageSize=20&version=1.12.2) and [WorldEditCUI](https://www.curseforge.com/minecraft/mc-mods/worldeditcui-forge-edition-3/files/3191629) installed.

Your first step is to go into your build world and create a floating platform to build on. The height depends on how large your structure is, I typically just put it around Y80-100. Building in the air allows easily editing the underside of your structures. Use `//pos1` and `//pos2` to set two markers with WorldEdit at opposite corners to form a square (targets where you're currently standing), then use `//set blockName` of the ground block that you're structure is likely to generate on. Size doesn't matter, you can always add to it later:\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/example_1_platform.png" alt="Floating platform" width="630" height="360">\

Then build your structure. This just makes it easier to place blocks. Should you need to expand your platform, repeat the above process along the sides or even overwrite the previous one with a larger platform (if your structure doesn't extend below the platform. Don't accidentally overwrite it). Should you make an edit mistake, you can use `//undo` to revert your last command (works effectively up to three times). Once you're done, select the corners of your structure using the wooden axe (WorldEdit converts this into an edit tool when installed):\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/example_1_platform_struc.png" alt="Floating platform structure" width="630" height="360">\
You want to select only until the corners of your structure. Break a block to select the first point, and then right click or use `//pos2` to select the second point at an opposite corner. Then stand somewhere inside your structure and use `//copy`. Use a good reference point such as a corner or side, as when you paste it, it will be copied from that point. 

Now get out a tool (can be any item, I like using named tools to keep track of them as you can't bind multiple WE functions to the same tool) and run the following command to bind the WorldEdit brush to it: `/brush sphere minecraft:stone 4`. You can adjust the last number to change the sphere size depending on how big your structure is. Very large spheres will need smaller spheres to fill in the gaps. Now, start creating a grid of spheres on the ground roughly 20-30% wider in diameter than your structure:\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/example_1_blob.png" alt="Blob" width="630" height="360">\
Then select the top 2-3 layers with WorldEdit and use `//set air` to flatten it. This blob will act as your structure's base. You'll likely need to fill in any weird holes. The goal is to make a semi smooth mound (don't smooth it too much as an irregular shape is more natural):\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/example_1_holes.png" alt="Blob holes" width="630" height="360">\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/example_1_blob2.png" alt="Blob flat" width="630" height="360">\
Once you're done, use WorldEdit to select the top 2-4 layers depending on structure/ blob size, and run the command `//replace minecraft:stone reccomplex:generic_solid` to cover the top with Natural Floor.\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/example_1_blob_done.png" alt="Blob flat" width="630" height="360">\
Note how the portions circled in blue extend to the edge of a straight face. This is something you'll want to avoid as the Natural Floor can create weird hair pockets like this. You'll want to taper it back like in the green circles. 

Now choose a position on your base depending on your relative position when you copied the top half, and use `//paste` to paste it in. You want the ground of your structure to line up with the ground of your base. Use `//undo` if you need to make adjustments. For very large structures, it's better to create the blob first and just build directly on top of it, as pasting large structures is heavy on performance. Next, break up the border of the ground in your structure to blend it with the Natural Floor:\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/example_1_finished.png" alt="Structure pasted" width="630" height="360">\
Now select your structure's bounds with the Floating Block Selector and run `/#natural space` to fill it in with negative space:\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/example_1_struc_filled.png" alt="Structure filled" width="630" height="360">\

Now grab a tool and equip an air brush with `/brush sphere air 3` and then apply a mask with `/mask reccomplex:generic_space`. This will cause your brush to only affect the Negative Space blocks and not your build. Depending on your structure size, you'll want to make the sphere smaller or larger. Now while flying above it, start clearing out the space directly around any parts of your building. Then make a circular tapering away from your structure in a bowl shape, leaving the corners higher:\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/example_1_top_view.png" alt="Structure filled" width="630" height="360">\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/example_1_struc_filled.png" alt="Structure filled" width="630" height="360">\
The goal is to make a bowl shape that will more naturally cut out surrounding terrain. 
