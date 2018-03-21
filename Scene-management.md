Goal: *You want to create another scene (like an encounter)*

Steps:

**1. Pause the level manager**
 * The level manager can be disabled with *levelmanager.enabled = false*
 * If you are derived from EncounterBase, you already have a pointer to the level manager
 * Don't forget to enable it again, after the scene is unloaded

**2. Move instantiated objects to the loaded scene**
 * Newly instantiated object are created in the main scene. Since we unload the new scene some time, we expect all object of that scene to be deleted. That only happens if you move the newly created objects manually to the loaded scene. (Scenemangement.MoveToScene())
 * You need the scene name of the loaded scene - you can find it in the PersistentEncounterStatus
