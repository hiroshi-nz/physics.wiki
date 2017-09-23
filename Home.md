Welcome to the physics wiki!

Most of codes are in the Class directory. Followings are explanation of classes.


## Game logic
**Entities** Objects with properties like id, location, velocity, acceleration and mass.

**Environment** A 2D array of int for the environment where all of objects are placed.

**Example** How to initialize the environment and entities. Tick method is needed to be called periodically by a timer to move objects.


## Math
**XY** A container class for double-type xy coordinates.

**Line** Finding a line equation from 2 points and create the line. Required for path intersection detection.

**Vector** Need to be created, so I don't have to depend on the vector class from OpenGL library.

**MathHelper** Math snippets which doesn't exist in .NET. 


## Output
**Check** Generate human-readable output in a string. Debugging and proto-typing class till I implement 2D and 3D graphics. 

