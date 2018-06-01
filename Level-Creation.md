A new level (scene) is created thusly:


Every Level needs one [[LevelManager]]. The current [[Player]] needs to be linked to the LevelManager 
after it has been created by dragging and dropping the Player to the corresponding property in 
the inspector for the LevelManager.

Every Level needs one [[MissionManager]]
The MissionManager needs to be linked to the LevelManager by dragging and dropping 
the MissionManager to the corresponding property in the inspector. One [[Mission]] script
needs to be chosen and placed into the MissionManager. Since Missions have their own properties, 
they first need to be dragged into the inspector become their own component. 
After that, that component can be added to the MissionManager.

Every Level needs a [[HUDCanvas]]
The elements of the HUDCanvas in the hierarchy need to be linked to the 
LevelManager by dragging & dropping from hierarchy to the corresponding properties
in the inspector. The "MissionIndicator" element needs to be made visible to the
MissionManager in the same manner.

Every Level needs a [[Player]]
The player needs to be made visible to the LevelManager by dragging & dropping
the player onto the corresponding property in the inspector. The LevelManager needs to
be made visible to the Player in the same manner.

[[Nodes]] are placed on the level by dragging them as Prefabs from the "nodes" folder.
Every node has up to four connection to other nodes. Two nodes can be connected by having 
both in the hierarchy and then dragging and dropping each into the corresponding property
on the neighbour node. Alternatively, two nodes can be connected by selecting both in the hierarchy or the scene and pressing the combination "C + RightControl" (press "C" first, hold it and press RCtrl). The Player and other actors on the field have a CurrentNode property.
At design time this is equal to their starting nodes.

[[ICE]] (Intrusion Countermeasures) are the main obstacle. The prefabs are found unter "Actors"
and can be dragged and dropped anywhere in the level. Where they appear is governed by their
CurrentNode property. The LevelManager has an array of countermeasures. It has to have the 
correct size for all your ICE and everyone needs to be linked to the LevelManager with this 
array property.