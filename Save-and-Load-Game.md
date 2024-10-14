# How to
## Save
The game can be saved from the game at any time through the pause menu which will open by pressing 'ESC'. The save button will become available to be able to save said data (See the photo below)
## Load
The game can be loaded from the main menu currently and will eventually be able to be loaded from the pause menu. When opening the load menu, you will be able to see that the saves appear in a table format with two each row with information under each save. 
# Design Choices
The design of the load/game system is centralized the SaveLoadService which is used with its primary method save() and load() in conjunction with a GameState objects to keep track of the needed saved information which is the day, money and morality and modification time. These functions are called either by the pause menu (pause) or through the forestGameArea where the load method is called and if the file set exist, then the save file exist and the system should read from it. For now, the game files are simple called by the time they were created for simplicity. 
![UML](https://github.com/user-attachments/assets/ffadf482-e2aa-425c-a3c5-bc760484b18a)
These game states are saved using the fileloader class in a json file in the format shown below
```
{
  "day": 5,
  "money": 1200,
  "ModTime": "2024-10-03T14:30:00",
  "decisions": [
    {
      "statement": "Helped a stranded traveler.",
      "isGood": true,
      "decisionMade": "Yes",
      "decisionPoints": 10
    },
    {
      "statement": "Engaged in a risky trade.",
      "isGood": false,
      "decisionMade": "No",
      "decisionPoints": -5
    }
  ]
}
```