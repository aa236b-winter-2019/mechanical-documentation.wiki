## Cubesat feet
* During assembly the threads for the feet we tight enough to prevent attaching other components properly.  The tolerance stack up between the feet alignment features and the rail caused the feet to interfere with rail attachment.
* Integrate the feet into the top and bottom plate by epoxying them or machining them as one part to remove issues with tapping.  Possibly epoxy the feet to the plate first, then machine the holes into the combined epoxied parts for the feet that require pins or spring screws machine so you don't need to worry about matching the tap.
* Simplify the alignment features on the feet and waterjet the alignment features in the top plates since working on the feet is trickier.  Also move the alignment features away from the rail surfaces so you only need to worry about tolerance for the waterjet part and the feet, rather than also having to worry about tolerance for the gap in the rail.
* Another possible option is to integrate the rails, feet, and side walls similar to https://www.isispace.nl/product/1-unit-cubesat-structure/

## PC104 rails
* During assembly, the all thread rods were slightly longer than designed which interfered with the top and bottom electrical panels causing issues.
* Another issue during assembly was aligning the PC104 mounting nuts accurately to keep the board level and positioning the rods vertical so the rails line up.  Since the nut has to be threaded most the length of the all thread rod and was a high tpi moving the mounting nuts was time consuming. 
* The PC104 rails made packaging the deployment switches difficult and the hole pattern was visibly tricky to figure out what the proper orientation is while mounting boards without checking each one.  The boards themselves were a very tight fit limiting requiring a thin wall structure and made assembly difficult.
### Improvements
* Instead of running all thread from top to bottom end plates, use stand offs (either standardized cot standoffs or 3d printed ones) from board to board and only mount to one end plate.  That allows you to completely mount and work on the electrical and have that set prior to full assembly.  It also removes tolerance issues between the rod lengths.  The electrical stack up could be set up prior to integration with the rest of the assembly then. Also, by only connecting the stack from one side of the cubesat moves the rails out of the way of the deployment switches if they are on the opposite side.

## Overall structure improvements
* Use the External PCB boards as structure using the rail L brackets to connect the sides and L brackets to connect the end pcb boards to take advantage of the accuracy of the PCB holes.  It could be possible to use the top and bottom PCBs as the end plates rather than water jetting separate plates.
* Mounting the rails to the side panels and then using hinges to mount the side panels to the base panel could make assembly easier.
* Using epoxy for the deployment switches was fine, it was easier to crimp the end of the teflon rod than adding an epoxy blob to it. 
* 3d printing the top plates with high temperature/high performance 3d printed materials like PEEK, Ultem, carbon fiber or metal (which are on the expensive side) with threaded inserts to remove and/or simplify the alignment and mounting of the feet, rails, and switches would also fix multiple issues we ran into.
