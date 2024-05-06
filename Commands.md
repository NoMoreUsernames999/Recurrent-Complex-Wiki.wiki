# WIP

Command:fill

This command fills the area completely with any block - also random compositions of metadata.

Example: fill a selected region with spruce planks (note: need to enter meta data tag):

/#fill minecraft:planks --metadata 1

Use --shape sphere to fill in the shape of a sphere or circle instead. 

Replacing Blocks

Note that this also functions as a replace command by offering the second parameter ([positioned block expression](https://minecraft-recurrent-complex.fandom.com/wiki/Expression)), e.g. to replace stone with dirt:

/#fill dirt stone

--flood <directions>

This command floods the material around it with any block. This is useful for filling unusual shapes with a kind of block, for example lakes or houses. By default, all air blocks are flooded, but this can be modified by providing a source block expression parameter. 

Command:natural

This command is useful for adding a good basis of Natural Floor blocks for your structure.

First, select an area about 2 blocks bigger than your structure. The command will - in very basic terms - place [Natural Floor](https://minecraft-recurrent-complex.fandom.com/wiki/Natural_Floor) blocks below base blocks, and [Negative Space](https://minecraft-recurrent-complex.fandom.com/wiki/Negative_Space) blocks where it believes the structure doesn't extend to.

/#natural smart

Calls floor and space at once.
/#natural space

This command analyzes the selection, looking for air that is not supposed to be part of the structure and replacing it with negative space. This will make the structure integrate well with nearby constructs and terrain.
/#natural floor

This command analyzes the selection looking to find the floor and adding natural floor blocks below it, to make it integrate into the terrain well. 

Command:copy

This command copies the selection to the internal pasteboard.

To paste, use the command Command:paste, or Command:pastegen if you want to paste with generation features.

Command:move

This command moves the selection, and all of its contents (as if copy-pasted), to a new position. The previous area is filled with air.

Use --duplicate (or -c) to copy the selection instead of just moving it. 

Command:selection

Collection of several selection related commands. Use as /#selection <subcommand> <parameters...> 

clear

Clears the selection.
get

Outputs the current selection and information about it as text.
set

Sets either one or both of the current selected points using the flags --first or --second. If none are set, both points will be set to the coordinates. If both are set, the command expects both the first and the second parameters as ordered inputs.

Examples

set ~1 ~1 ~1

set 4 2 1 --first

set 5 2 5 10 8 10 --first --second
#selection crop

Shrinks the selection until the entered block expression is no longer valid for all blocks.

This may save you some time in selecting structures in their entirety.

Examples

shrink is:air

shrink stone
wand

Expands the selection until the entered block expression is no longer valid for any block. By default it expands until there is air on all sides.

This is useful for selecting a fully excavated structure without needing to fly around it on all sides.
shrink

Shrinks the selection by the entered length.
expand

Expands the selection by the entered length. 

Command:reload

Reloads all custom loaded data on the fly. For example, structures from 'genericStructures', or inventory generators from the 'inventoryGenerators' directory. 

Command:gen

This command generates a structure randomly, comparable to how the world generator would do it.

Very useful for testing structures you may or may not have made yourself.

If you want to edit the source of a structure, use [Command:import](https://minecraft-recurrent-complex.fandom.com/wiki/Command:import) instead.

Command:import

Generates the structure in the same style as it was built.

Useful for editing a previously made structure. If you want to generate it randomly instead, use [Command:gen](https://minecraft-recurrent-complex.fandom.com/wiki/Command:gen).

Command:export

Exports the current selection to a structure (including entities, blocks and tile entities). You can also specify a name to copy another structure's spawn data. This is especially useful for making small changes to a structure, and then using the previous version's spawn data to just overwrite its world data instead.

Opens a GUI to edit the metadata when executed.

Remember, you can also use this do save your progress on a structure, since you can later 'just' edit the relevant parts by using either [Command:import](https://minecraft-recurrent-complex.fandom.com/wiki/Command:import) to edit the world data, or [Command:editstructure](https://minecraft-recurrent-complex.fandom.com/wiki/Command:editstructure) to edit the metadata.

Command:edit

Command:paste

Pastes the current pasteboard to the specified coordinates. Use [Command:copy](https://minecraft-recurrent-complex.fandom.com/wiki/Command:copy) to copy an area.

Use --generate to try trigger generation using a default structure setup.

Command:biome

Lists any biome types' biomes, or any biome's biome types.

Useful for structure generation info - to figure out what types to set where.

Example Usage:

/#biome get deep_ocean

/#biome list WATER 

Command:dimension

Lists any biome types' dimensions, or any dimension's dimension types.

Useful for structure generation info - to figure out what types to set where.

Example Usage:

/#dimension get 0

/#dimension list TOP_LIMIT 

Command:confirm

Command:cancel

Command:preview

Switches the current selection mode. Setting the mode to 'none' will change all operations to perform instantly. Setting the mode to 'shape' will change it to preview again.

Command:files

This command opens the structures directory, saving you to look for it yourself.

Command:decorate

This command decorates a range of biomes naturally, as if by world generation.

This is useful for retrogeneration - in other words, if you've added Recurrent Complex after generating a world and want to add some live to it in post.
--one

This modifies the decoration to place exactly one structure in the area. This is useful for decorating bland spots in your world with proper weighted random decoration, as well as roughly testing the decoration of particular setups. 

Command:setbiome

Sets the biome of the selected area. You can use the [Block Selector](https://minecraft-recurrent-complex.fandom.com/wiki/Block_Selector) to mark an area, or use [#selecting](https://minecraft-recurrent-complex.fandom.com/wiki/Command:selecting) to run it from a command block.

This is especially useful for giving generating structures their own biomes for custom mob spawning. I recommend placing [Generic Solid](https://minecraft-recurrent-complex.fandom.com/wiki/Generic_Solid) blocks below the structure where you want it to set the biome, adding a World Script Transformer to the structure that matches the block you used, and using it to run [WorldScript:Command](https://minecraft-recurrent-complex.fandom.com/wiki/WorldScript:Command) [#selecting](https://minecraft-recurrent-complex.fandom.com/wiki/Command:selecting) ~ ~ ~ ~ ~ ~ #setbiome plains on their positions. This will give you the most freedom with the shape of the biome.

Command:write

Saves a registry's entry to a file in one of the resources folders.

For example, you can run /#write structure IceThorn SERVER_INACTIVE to deactivate the IceThorn structure just for this server. This is especially useful for per-world progressional systems involving structures or loot.

The syntax is /#write [type] [identity] [active]

[type] can be a generation type like natural_generation_category or structure. [identity] can be a specific element in that category or all. [status] is a word filtering the elements of identity based on whether their status is ACTIVE or INACTIVE or all to include both. all three of these statuses may be prefixed by server_ or client_ to only output the configuration of the server or client. 

Command:retro

Retro-Generates all biomes that have not been generated in yet. It is recommended to use /#remember beforehand to make sure the retro generation does not destroy player-created structures.

Be careful with this: Structures can cut into placer creations and similar. For a more precise retro-generation, use [/#decorate](https://minecraft-recurrent-complex.fandom.com/wiki/Command:decorate).

You can also enter a [Resource Expression](https://minecraft-recurrent-complex.fandom.com/wiki/Expression) as parameter to generate in all existing biomes, but just if the structures match the expression. This is useful for retro-generating dungeons into the existing world once they've been unlocked.

Command:map

Runs a (compatible) command on a saved structure and immediately saves it again.

See also: /#mapall

This is very useful to make quick fixes for balancing. Another help might be /#containing to determine what structures to edit.

Usage:

 /#map StructureName SaveFolder Command <CommandArguments>

e.g.

 /#map MeteorSite ACTIVE #fill stone


Command:schematic

Collection of several schematic related commands.
import

Imports a schematic into the world.
export

Exports the selection to a new schematic file in the schematics directory.

Keep in mind schematic files are impersistent between worlds and mods - if you want to save your structure safely, it is recommended you use the structure format instead ([Command:export](https://minecraft-recurrent-complex.fandom.com/wiki/Command:export)).
convert

Converts a schematic to a structure file (opens the GUI to make changes to the spawn logic).

Command:&

Joins several commands together. Each parameter must be quoted.

Examples

/#& "say Hello" "say World"

/#& "#gen MeteorSite" "#confirm"

/#map MeteorSite /#& "#selection shrink 2" "#fill stone" 

Command:sight

A sight is a structure that has generated in the world. This is a collection of commands related to sights. 

forget

Forgets about one or more sights from the world.
id

Forgets a sight by UUID.
all

Forgets all sights at a specific position.
remember

Remembers the selection as a new sight. This is especially useful in survival maps to mark areas as certain structures, or in conjunction with the command [/#retro](https://minecraft-recurrent-complex.fandom.com/wiki/Command:retro).
check

Checks what sights are at a specific position (or where you stand). This is useful for figuring out what structures to disable, tweak generation for, and similar. [/#whatisthis](https://minecraft-recurrent-complex.fandom.com/wiki/Command:whatisthis) overloads to this.
info

Outputs info about an existing sight.

Command:sanity

Checks the setup and all active structures for common errors. 

Command:structures

A collection of subcommands related to structures.

lookup

Sends the player information about a specific structure:

    Whether it generates
    The author, link and commend from the metadata section

search

This command searches all structures for a given text. You can use this to search for structures by name, author or description. Use /#structures help search to find out how you can search. Here are some examples for options:
--containing Bearbeiten

This searches all structures for a given block. This is useful to keep the balancing correct in your mod pack. You can either disable the found structures, edit them, or run a universalTransformer to replace the blocks in question (see configuration GUI).
--list Bearbeiten

This searches just structures contained in a specific list
--maze Bearbeiten

This searches just structures contained in a specific maze.
Example Uses

/#structures search --containing domain=reccomplex

Searches all structures containing blocks from Recurrent Complex.
tweak

Opens a GUI where you can edit the spawnTweaks option from the config. The option allows you to easily tweak spawn rates (and thus, disable structures).

Depending on the changes you might have to [/#reload MODDED](https://minecraft-recurrent-complex.fandom.com/wiki/Command:reload) after tweaking.
