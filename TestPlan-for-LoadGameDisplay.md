# Test Plan for LoadGameDisplay
## Objective
The goal of this test plan is to verify the correct functionality of the LoadGameDisplay component. This includes ensuring that save files are correctly loaded, displayed, and selected, and that the back button navigates away from the menu correctly. The following components will be tested
* Components to be Tested
* LoadGameDisplay class
* create() method
* addActors() method
* Back button functionality
* Save file selection functionality
## Test Cases
### 1. Verify UI Elements Creation
Objective: Ensure that the LoadGameDisplay UI elements (title, save slots, back button) are correctly created and added to the stage.

Steps: 
1. Instantiate the LoadGameDisplay component.
2. Call create() method to initialize the component.
3. Check that rootTable and savesTable are created and added to the stage.
4. Verify the "Load Game" title is present.
5. Verify that the back button is present.
Expected Result:

rootTable is populated with the "Load Game" label, the save game slots, and the back button.
The rootTable is added to the stage.
### 2. Load Game Saves Display
Objective: Ensure that the component correctly displays available save files.

Steps:

Place several mock save files (e.g., save1.json, save2.json) in the local saves directory.
Instantiate the LoadGameDisplay component.
Call create() method.
Check if the saves are displayed in the savesTable.
Expected Result:

The number of save slots in the UI matches the number of save files.
Each save slot displays the correct file name without the .json extension.
### 3. Handle Save Selection
Objective: Ensure that clicking a save slot triggers the correct event with the save file name.

Steps:

Mock the event system to listen for the "start" event.
Instantiate the LoadGameDisplay component and call create().
Simulate a click on a save slot.
Verify that the correct save file name (e.g., save1.json) is passed to the "start" event.
Expected Result:

The "start" event is triggered with the correct save file name.
### 4. Handle Back Button Click
Objective: Ensure that the back button triggers the correct event to exit the menu.

Steps:

Mock the event system to listen for the "exit" event.
Instantiate the LoadGameDisplay component and call create().
Simulate a click on the back button.
Verify that the "exit" event is triggered.
Expected Result:

The "exit" event is triggered when the back button is clicked.
### 5. Test with No Saves Present
Objective: Verify the behavior when no save files are present.

Steps:

Ensure the saves directory is empty or does not exist.
Instantiate the LoadGameDisplay component.
Call create().
Expected Result:

The savesTable is empty or shows a placeholder message (if implemented) indicating no saves are available.
### 6. Verify Save File Naming Edge Cases
Objective: Test how the component handles edge cases like save files with special characters or very long names.

Steps:

Create save files with special characters (e.g., save!@#.json) and long names (e.g., this_is_a_very_long_save_name.json).
Instantiate the LoadGameDisplay component and call create().
Check if the save files are displayed correctly.
Expected Result:

The save files should be displayed with their names correctly truncated or formatted, without causing UI layout issues.
### 7. Validate FileLoader Integration
Objective: Ensure that FileLoader.getFiles() properly interacts with the local file system to retrieve save files.

Steps: Mock the FileLoader.getFiles() method to return a predefined set of file handles.
Instantiate the LoadGameDisplay component and call create().
Check that the mocked save files are loaded into the UI.
Expected Result:

The mocked save files are correctly displayed in the UI.
### 8. Stage Set/Reset
Objective: Ensure that setStage() method behaves correctly when setting a stage.

Steps:

Create a mock Stage object.
Call the setStage() method with the mock stage.
Verify that the rootTable and other components are added to the mock stage.
Expected Result:

The UI components are correctly set on the given stage.
### 9. Draw Method Test
Objective: Ensure that the draw() method works as intended, even though it may not be used in this context.

Steps:

Mock a SpriteBatch object.
Call the draw() method of LoadGameDisplay with the mocked SpriteBatch.
Verify that no unexpected errors occur during the method execution.
Expected Result:

The method executes without errors.