The Nodes are the elements of the playing field that the [[Player]] mainly interacts with.
Nodes have neighbour Nodes. The game automatically draws a path between neighbouring nodes.
Ho to do that see [[Level Creation]].

Nodes also can contain Actions and Encounters

**Actions:** Actions are scripts that have the "SpecificAction" Monobehaviour. They can be found
in the folder "Scripts/Actions". An Action script needs to be its own Component. Drag it onto
the inspector of the given Node and release it when hovering between two components. After the 
script has become a component, drag and drop that component onto the "Action" property.

**Encounters:** There is a dropdown field in the inspector of the child component "EncounterStub"
of every Node. The encounter to be used can be chosen here.

Nodes come in different "Ingame Flavours"

**System Access Node:** This is the starting point of a level or a transition point between subnets if 
a level is bigger.

**Subprocessor:** Bridges between other nodes. Can contain access restriction measures.

**Data Store:** Contains uesfull data, currency or upgrades and nasty surprises.

**Inout Port:** Used to connect in-game to other devices like input terminals. 
In the game context this is used as target for a player winning condition.

**Slave Node:** Used to connect in-game to other devices like cameras or complete production lines. 
In the game context this is used as target for a player winning condition.