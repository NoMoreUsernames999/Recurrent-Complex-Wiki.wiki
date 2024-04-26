### Prerequisite Knowledge

**Required:**\
[Items & Blocks](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Items-&-Blocks).\
[Building A Structure In Depth](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Building-A-Structure-In-Depth).\
[Expressions & Generation Logic](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Expressions-&-Generation-Logic).\
[Structure Script Block](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Structure-Script-Block).\
[Making A Maze](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Making-A-Maze).\
**Optional:**\
[Structure Types](https://github.com/NoMoreUsernames999/Recurrent-Complex-Wiki/wiki/Structure-Types).

# Basic Town Concepts

Towns, like labyrinths, use the maze generator, but in a different way. The basic concept of a town is that maze rooms become **neighborhoods** and buildings themselves are generated on **lots**. Neighborhoods are essentially maze rooms that are just sections of land open to the sky. Lots are designated areas inside neighborhoods with structure script blocks that generate the actual buildings in your town. This system allows the layout of the town and the placement of buildings to be completely randomized. Unlike a labyrinth, towns generate on the surface and typically also have things like walls around them or sections within the maze bounds that are part of the parent structure. Because it's generating on the surface, the parent structure of the town is also given a base of flat land to generate on and tapering underneath to terrain blend.

# Designing A Town

The first step to creating a town before you start creating the layout is to design its concept. You may want to find answers to these steps in order:
- **Concept:** What do you want the town to feel like? What type of people, or even species, lives in it? What's the cultural background of its inhabitants? If you want to go in-depth, what events occurred in their pasts, what religion formed them, and what's their cultural hierarchy?
- **Geography:** What type of terrain does the town usually occur in? How have the people adapted to their surroundings?
- **Composition:** What types of 'neighborhoods' or special sites does your town have? How far does it reach out?
After you are done designing, you should have a good idea of how your towns generally look, and what design rules you'd have to look out for when building one. These questions can help with deciding on a build style, aesthetic, block palette, etc.

When it comes to designing the layout of a town, similar to labyrinths, there is really no restriction to what you can do with it. Your town could have walls, or not. It could be medieval with houses and a castle in the middle, it could be cyberpunk themed with tall buildings, or even nature themed with tree houses and bridges spanning multiple floors. You can make it any shape, underground, a set of floating islands connected by bridges, or even make something that's not a typical town; a ruined dynamic castle for example. The only thing that separates towns from labyrinths is that most rooms have a structure generator block, and the rooms themselves don't usually have walls.

# Creating A Town Layout

