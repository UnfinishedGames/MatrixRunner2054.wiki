Missions are scripts that govern the behaviour of the [[MissionManager]]. They can be found under Scripts/Missions.
Always pick the <Missionname> script, not the <Missionname>Implementation script. Only <Missionname> is an inspector
compatible Monobehaviour! Since Missions have their own properties, they first need to be dragged into the inspector 
become their own component. After that, that component can be added to the MissionManager.