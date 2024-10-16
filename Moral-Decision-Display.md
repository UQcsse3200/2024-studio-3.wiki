[Moral System](https://github.com/UQcsse3200/2024-studio-3/issues/102) by Team 8

# **Description**

In the updated moral system, players must make decisions that affect the next day as well as the game's ending. On screen, the Rhino Mafia Boss will present the player with a moral dilemma. See the Storyline wiki for all moral dilemmas [[here](https://github.com/UQcsse3200/2024-studio-3/wiki/Storyline)](https://github.com/UQcsse3200/2024-studio-3/wiki/Storyline).

# MoralDayX

For each moral decision (total 4), a different screen is created for each one. These classes have the same core code, but changes in background image to represent the choice being given to the player, as well as character dialogue. The classes are named MoralDay1Cutscene, MoralDay2Cutscene, MoralDay3Cutscene, MoralDay4Cutscene - and hence will be referred to as MoralDayX.

# Key Features

1. **Scene Setup**: The class creates two key scenes, which introduce the moral dilemma and the player's decision. Each scene displays specific background images, characters, and dialogue related to the story.
2. **Customizable Scene Text**: The class allows for customizable dialogue through `sceneText`, which provides the Mafia Boss's dialogue and instructions for player input.
3. **Multiple Visual Elements**: Scenes feature various images, such as the Mafia Boss character, decision icons (yes/no), and thematic icons representing the dilemma (e.g., laundering money). Each image has a defined position and scale for proper in-game display.
4. **Asset Management**: The class efficiently manages the loading and display of textures, including background images, character artwork, and icons, via the `ResourceService`. The assets are preloaded to ensure smooth cutscene transitions.
5. **Modular Design**: The class structure is modular, making it easy to adapt the cutscene for future days (e.g., MoralDay2, MoralDay3) with minimal changes in dialogue and image paths, while maintaining the core logic.

# Fields

- `textures (String[])`: Stores file paths to the background images used in the cutscene.
- `animations (String[])`: Placeholder for animations, if required in future scenes.
- `images (String[])`: Stores file paths for character sprites, moral icons, and decision icons.
- `scenes (Array<Scene>)`: Contains the individual scenes that make up the cutscene, each with its own dialogue and visual elements.


# Constructor

- `MoralDay1Cutscene()`: Initializes the cutscene by calling the parent constructor from the `Cutscene` class and preparing the scenes to be shown.

# Methods

- `setupScenes()`: This method sets up the two main scenes (createScene and createScene2), each with its own set of dialogue and visual elements.
- `createScene()`: The first scene presents the player with dialogue from the Mafia Boss about laundering money, setting up the moral dilemma. It also displays the Mafia Boss character and thematic icons.
- `createScene2()`: The second scene gives the player instructions to press "yes" or "no" to make their decision. It displays decision icons (yes/no) and the Mafia Boss character.
- `loadAssets()`: Preloads the necessary textures (backgrounds, character sprites, and icons) using the ResourceService to ensure the assets are ready before the cutscene begins.
- `createEntities()`: Placeholder method for creating specific entities related to the cutscene, if needed in future expansions of the game.

# MoralDayOne
![moneylaunder copy](https://github.com/user-attachments/assets/d33962c5-4ab1-4bf4-a58a-6c843bcbd8b5)


# MoralDayTwo
![gamblingnight copy](https://github.com/user-attachments/assets/afafd346-7acb-4033-9d0a-8362bd22fc5a)


# MoralDayThree
![wanted copy](https://github.com/user-attachments/assets/85e95819-7f41-45d7-b8aa-eda2903d3b56)



# MoralDayFour
![drugs copy](https://github.com/user-attachments/assets/bf02a403-9706-4711-ae46-67f0e3009187)



# **UML**
UML diagram of MoralDayOne

<img width="111" alt="image" src="https://github.com/user-attachments/assets/327f5067-7376-4926-9bdc-ce1eec99a6b7">


UML diagram of MoralDayTwo (follows same structure of MoralDayOne)

<img width="111" alt="image" src="https://github.com/user-attachments/assets/688ba31e-515f-4b50-86e1-dc0fb2a20be6">


UML diagram of MoralDayThree (follows same structure of MoralDayOne)

<img width="111" alt="image" src="https://github.com/user-attachments/assets/eaf3a94a-ce5f-459f-9b42-af8d8255d194">


UML diagram of MoralDayFour (follows same structure of MoralDayOne)

<img width="111" alt="image" src="https://github.com/user-attachments/assets/8e61451c-7e93-495c-b4ad-5cf1dab7d495">





