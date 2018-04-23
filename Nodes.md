The Nodes are the elements of the playing field that the [[Player]] mainly interacts with.
Nodes have neighbour Nodes. The game automatically draws a path between neighbouring nodes.
Ho to do that see [[Level Creation]].

Nodes also can contain Actions and Encounters.

**Actions:** To be continued

**Encounters:** There is a dropdown field in the inspector of the child component "EncounterStub"
of every Node. The encounter to be used can be chosen here.

Nodes come in different "Ingame Flavours"

**System Access Node:** This is the starting point of a level or a transition point between subnets if 
a level is bigger.

**Subprocessor:** Bridges between other nodes. Can contain access restriction measures.

**Data Store:** Contains uesfull data, currency or upgrades.

**Inout Port:** Used to connect in-game to other devices like input terminals. 
In the game context this is used as target for a player winning condition.

**Slave Node:** Used to connect in-game to other devices like cameras or complete production lines. 
In the game context this is used as target for a player winning condition.