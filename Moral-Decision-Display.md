[Moral System](https://github.com/UQcsse3200/2024-studio-3/issues/102) by Team 8

# **Description**

In the updated moral system, players must make decisions that affect the next day as well as the game's ending. On screen, the Rhino Mafia Boss will present the player with a moral dilemma. See the Storyline wiki for all moral dilemmas [[here](https://github.com/UQcsse3200/2024-studio-3/wiki/Storyline)](https://github.com/UQcsse3200/2024-studio-3/wiki/Storyline).

# MoralDayX

For each moral decision (total 4), a different screen is created for each one. These classes have the same core code, but changes in background image to represent the choice being given to the player, as well as character dialogue. The classes are named MoralDayOne, MoralDayTwo, MoralDayThree, MoralDayFour - and hence will be referred to as MoralDayX. (this may be simplified in future sprints to extend the CutScene class). 

# Key Features

1. **Visibility Control**: The screen can be toggled between visible and hidden states using the `toggleVisibility` method, which also controls the game’s pause and resume functionality.
2. **Background and UI Layout**: The layout is structured using a table, allowing flexibility in adding background images, buttons, and labels.
3. **Question Display**: The moral dilemma is customisable via the `setQuestion` method, letting the game dynamically change the decision text.
4. **Event-Driven Activation**: The screen is activated through event listeners, such as the end of a day (`TOMORAL` event), making the UI reactive to in-game events.

# Fields

- `layout (Table)`: Manages the layout of UI elements for the moral decision screen.
- `moralStep (int)`: Tracks the progress of moral decision events or tutorials.
- `isVisible (boolean)`: Indicates whether the moral decision screen is visible.
- `game (MainGameScreen)`: Provides access to the main game screen, enabling pausing/resuming based on the visibility of the decision screen.
- `backgroundImage (Image)`: Stores the background image for the moral decision screen.
- `question (String)`: The text of the moral dilemma or question displayed to the player.

# Constructor

- `MoralDayOne()`: Initialises the class, setting up references to the game screen and setting initial visibility to `false`.

# Methods

- `create()`: Initialises the layout for the UI, setting up background images, labels, buttons, and attaching event listeners to trigger the moral decision screen when certain game events occur (e.g., the end of a day in the game).
- `setQuestion(String question)`: Updates the question displayed on the moral decision screen, returning `true` to confirm the update.
- `show()`: Makes the moral decision screen visible, pausing the game when the screen is shown.
- `hide()`: Hides the screen and resumes the game, signalling the end of the decision.
- `toggleVisibility(int day)`: Toggles between showing and hiding the moral decision screen based on its current state.
- `getVisible()`: Returns the current visibility status of the screen.
- `draw(SpriteBatch batch)`: Placeholder for rendering, with drawing handled by the stage.
- `setStage(Stage stage)`: Placeholder method for integrating the UI with the stage.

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

<img width="158" alt="Screenshot 2024-10-02 at 10 33 07 pm" src="https://github.com/user-attachments/assets/15b9d0f9-2b74-45f2-a36f-8cff062caaec">


UML diagram of MoralDayTwo (follows same structure of MoralDayOne)

<img width="98" alt="Screenshot 2024-10-02 at 10 33 53 pm" src="https://github.com/user-attachments/assets/7119cb76-f7b7-4723-8d9b-01a8b3c4cff1">

UML diagram of MoralDayThree (follows same structure of MoralDayOne)

<img width="149" alt="Screenshot 2024-10-02 at 10 34 16 pm" src="https://github.com/user-attachments/assets/a0c60edd-0b4e-4954-853a-230d0880219a">

UML diagram of MoralDayFour (follows same structure of MoralDayOne)

<img width="159" alt="Screenshot 2024-10-02 at 10 34 38 pm" src="https://github.com/user-attachments/assets/402b840d-dcc0-4db5-b963-0935531b0301">

![cutscene1 drawio](https://github.com/user-attachments/assets/532eba7e-e157-4356-af56-7dba4bbf7596)





