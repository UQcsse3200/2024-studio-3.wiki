# Introduction
The recipe card provides the player a way to quickly check their recipes at a glance. The recipe card is opened whenever the player presses their "Enter" key. This documentation describes the structure and functionality of the RecipeCardDisplay class.
![image](https://github.com/user-attachments/assets/e687698a-ed7f-4ff6-9546-b0d8b3d2ce6a)
# RecipeCardDisplay
### Key Components and Fields
* **isVisible**: Tracks whether the recipe card is currently visible.
* **game**: A reference to the MainGameScreen to control pausing and resuming of the game.
* **logger**: Logs interactions with the recipe card.
### Visual Elements
* **toggleVisibility()**: This method is to toggle the visibility of the recipe card and pause / unpause the game accordingly.
### Input Handling
* **create()**: This overridden method listens for a key input (the "Enter" key) to toggle the visibility of the recipe card. When "Enter" is pressed during the game, the recipe card appears, pausing the game. Pressing "Enter" again hides the card and resumes the game.
# UML Diagram
![image](https://github.com/user-attachments/assets/8b678104-63a6-44b7-82de-21714fcb2185)
