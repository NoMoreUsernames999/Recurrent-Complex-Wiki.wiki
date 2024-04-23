# Maze Basics

**What is a Recurrent Complex maze?**

An RC maze is essentially a parent structure that spawns naturally and triggers the procedural generation of its child structures. The child structures are maze pieces, called "rooms," and are what make up the maze. These can be of any defined shape and purpose, with typical examples being corridors, bends, 4 way intersection, etc. Think of them as the building blocks of your maze. A parent structure with a maze generator script block will generate naturally and then trigger a sequence of these building blocks until your maze is constructed with a path between the entry/ exits, using the rules you define in the maze generator.

What you use mazes for, and what exactly a maze can be, is entirely defined by the pack dev. While the generic maze type of twisting corridors that loop around, have dead ends, and treasurer rooms (henceforth referred to as **labyrinths**) is the most common use; it is certainly not the only one. The only requirements for a maze is to have a valid path through the defined exit points. Other than that, you can do literally anything you want with it. You could create typical buried dungeons, natural dungeons inside giant trees, a dynamic cave system of a monster's hive, dynamic bunkers or moon bases, or even a spaceship whose internal layout is randomized.   

### Planning a maze layout:

Your maze needs a **base room size**, a **maze size**, and a selection of two or more exits.

**Base room size:**

This is an arbitrary value. Your base room size is the dimensions, in blocks, of your default room (these are called **components**). All rooms in your maze must be a multiple of your component. For example, if you decide your base size is [5x,3y,5z] blocks, then your smallest room must be equal to this. Here is our hypothetical room:\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/maze_base_room_example.jpg" alt="Base room size" width="640" height="360">\
If you want to make a room that is larger, you can multiply by an integer along any axis based on your component's dimensions. E.g [10,4,5] would give your room twice the base length in the X direction. [15,3,10] would give it three times the length in the X direction and two times the length in the Z direction. Think of components as invisible boxes that comprise each room. Here, we have a room that is 3 components long in the X direction, and 0 components long in the Z direction:\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/maze_component_long.jpg" alt="Base room size" width="640" height="360">\
Wait what? 0 components? Yes, that's right, and this is an important distinction. Component lengths when defined in the rules of the script blocks do not use numbers that represent the number of components in your room. They use numbers that represent how many additional components on top of the default your room size is. So a component size of [0,0,0] in our example would create a room that is [5,3,5]. Our above room would have a room dimension of [2,0,0]. 2 additional components in the X, and 0 additional components in the Y and Z axis.\
Here is another example with a room that has a component size of [1,0,1]:\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/maze_component_full.jpg" alt="Base room size" width="640" height="360">\
Note: the actual contents of your rooms can be whatever you want as long as it fits within the confines of your component sizes. You could even have rooms without walls if you wanted.\

**Complete maze size:**

Now that we understand how rooms and components work, we'll cover maze size. Your maze size is the maximum allowable size, **as multiples of your base component size**, that the maze can be. Think of it as a grid where each square in the grid has the dimensions of your base component. So given our theoretical base room size here of [5,3,5], if you set your maze size to [10,0,10], then the size in *blocks* of your maze will be 50x50 (your maze can have rectangular sizes too, or even oblong or partial prisms). Your maze will be able to fit 10 components in the X axis, and 10 components in the Z axis (remember that components are not rooms. Rooms can be multiple components in size).

Rooms can be whatever size and shape you want, and will generate to fit within the maze size. If a room has an invalid orientation because of its size, it won't generate or will be replaced with a smaller room. While you can fit fancier builds within them, larger rooms means fewer individual rooms to generate within your maze, and consequently will make it less dynamic. Find the right balance of component and room size for your build.

# Creating Rooms

To build your maze, you create each room as a separate structure and export it using the "Maze Component" generator type (make sure that you are selecting the correct amount of blocks! If a room is off by even one block, it can royally mess up your maze).\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/maze_component_window.jpg" alt="Base room size" width="640" height="360">\
In this window you will have a several options: 
- **MazeID:** This is the unique identifier of your maze, and needs to be the same on all of your rooms for this maze. To keep things organized, I recommend making your maze ID the same as your maze's name, e.g an ID of CorruptedDungeon and a parent structure name of CorruptedDungeonParent.
- **Weight:** The spawn weight this room has. 
- **Rooms:** This decides the size of the room for the structure by specifying its component multiple. You can actually define room shapes that are irregular by using multiple entries. "Additive" values will mark actual parts of the room, and "subtractive" values will mark empty space. So if you wanted to create an L shaped room with the layout as shown below, you'd specify "additive range X2 Y0 Z2" (outlined green), and then "subtractive exact X2 Y0 Z2" (move both sliders. This targets the component location in the room outlined in red. Each small coloured square shows a component size within this room). This works in the Y direction as well. Note that irregular room sizes will restrict what rooms can generate next to them, so keep your designs reasonable.\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/maze_bend_example.png" alt="Irregular room" width="640" height="360">\
- **Exits:** These are where the holes/ paths in the walls of a room are that let you walk between rooms. If you have a component that is base size, just add an exit for each entrance, and set the Side to wherever the exit is facing (check f3). However, if your component is bigger than the base size, then you will need to edit the Position sliders. E.g let's look at one of the previous examples:\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/maze_component_long.jpg" alt="Path example" width="640" height="360">\
If we treated R1 and R2 as a single room, we would have one exit facing South, and one facing North. If for this structure we are using a [5,3,5] component size, that would make this room [1,0,0] because we are extending beyond the base size once in the X direction. So we would go into the Exits tab, click the plus sign twice (one for each exit), click into the menu of the first exit tab we just added, and then set the exit Face to South (for the R1 section). Then we go into the other exit tab and move the X Position slider to 1, and then set the exit Face to North (for the R2 section).\
<img src="https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/blob/main/images/maze_component_path_window.jpg" alt="Path window" width="640" height="360">\
Whatever the design of your rooms, the location of their doors/ paths will need to be predictable and consistent so that different rooms connect properly properly when next to each other, so you must follow a doorway pattern. E.g. putting doorways in the exact center of a room, making two doorways on a given side always inset two blocks from the edge, making sure offset doorways have connection rules defined in the scripts that specify the matching side on another component (I'll cover that later), etc. You can experiment with different methods, and there really are a lot of ways to go about it.  

# Maze Parent Structure

The parent structure, as stated, is the structure that triggers the generation of a maze script block. Maze parents are the only parts of a maze that generate naturally. They are basically regular structures, but with a maze script block inside. Where you position your maze block is up to you as you can shift the start point of the maze to be anywhere you want, just remember that it will generate outwards in the positive direction. E.g: If you want the maze to generate centered from the script block, you'll have to shift towards a negative offset.

Once your entrance/ parent structure is built, you'll want to set up all the rules in the script block for your maze. Note: Your parent structure can be any size and design you want so long as it doesn't cross into the maze's boundaries as it will get overwritten by rooms when they generate. Using an earlier example, if you wanted to make a spaceship with a randomized internal layout, the "shell" of the spaceship would be part of the parent structure, with the inside hollowed out to allow for the maze to generate (and the maze bounds set to be contained within it).\
Anyway, start by setting your script block to maze generator:\
<img src="" alt="Base room size" width="640" height="360">\
  



<img src="" alt="Base room size" width="640" height="360">