### Within OpenAgua
Unfortunately, OpenAgua's map editor is still a bit buggy.

The main way to Q/C in the OA map editor is to go to edit mode (3rd button from top in upper left corner of map) and move a node. You will see right away if everything is correct or incorrect. There are three things that can happen:
1. The topology is correct, and everything moves in an expected, connected way.
2. The topology is correct, but there are some extra vertices that you didn't notice before. You can delete extra vertices. Note that this error happens in WEAP too sometimes.
3. The topology is incorrect. In this case, what should be a node that connects multiple links is in fact more than one node. This will take some practice to fix. In general, it's best to start by creating the nodes you need, then creating links that connect from one node to another. No matter the network creation method, usually it works, but sometimes it doesn't. Hence, the need to Q/C.

### Via Python
This applies to the Pywr json file. The best tool is the schematic generator script in `system_schematic.ipynb` Jupyter Notebook script in the main folder. You might need to play around with it, but in general it should work as is. You can then check the schematic visually.

**Some Pywr topology principles**:
* Nodes with 2 or more outflows should be reservoirs, even if with zero storage. (Note that all reservoirs need to have `initial_volume` defined.)
* All inflows should be Input or an Input subclass (e.g., Catchment)
* All outflows should be Output or an Output subclass