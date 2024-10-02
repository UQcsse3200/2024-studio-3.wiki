# Test Environment
* **Framework:** JUnit 4
* _Objects Used: Cutscene, ResourceService (mocked), GameTime (mocked), Entity (mocked), EventHandler (mocked), Scene (mocked)

# Test Cases - Testing SensorComponent Methods
1. Cutscene Initialisation - The purpose is to verify that the Cutscene is properly initialised with necessary components like ResourceService, GameTime, and the entity's event system. The expected result is that the Cutscene object, GameTime, and ResourceService should not be null, and the event handler from entity.getEvents() should be correctly set up.

2. Asset Loading - The purpose is to ensure the correct assets are loaded for the cutscene by ResourceService. The expected result is that ResourceService.loadTextures() should be called with appropriate texture paths, and ResourceService.loadAll() should ensure all required assets are loaded.

3. Scene Setup -  The purpose is to verify that the cutscene's scenes are properly set up with background images and text. The expected result is that the correct number of scenes should be created, with the first scene containing the expected background image and dialogue.

4. Entity Creation - The purpose is to confirm that the entities like background and animation are created and registered correctly during the cutscene. The expected result is that when loadScene(0) is called, the entities are created, and ServiceLocator.getEntityService().register() is called for each entity.

5. Scene Transitions - The purpose is to ensure the cutscene transitions to the next scene after the current scene's duration has passed. The expected result is that the scene should not transition before the time is up, but should do so afterward, and trigger the "cutsceneEnded" event if no more scenes exist.
                      
6. Handling Entity Disposal - The purpose is to verify that all entities are disposed of correctly when transitioning between scenes or when the cutscene ends. The expected result is that disposeEntities() is called, each entity is disposed, and ServiceLocator.getEntityService().unregister() is called for each entity.