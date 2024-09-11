[Moral System](https://github.com/UQcsse3200/2024-studio-3/issues/102) by Team 8

# **Description**

The moral system adds depth to the gameplay, challenging players to make quick decisions that affect future levels. On-screen, a mysterious character presents players with a moral dilemma. For example, players might be asked, “Add catnip to the meal for $10?”—tempting them to choose an unethical option in exchange for money.

# MoralDecisionDisplay

The MoralDecisionDisplay class is intended to challenge the player by providing them with various moral decisions. The objective of this task is to render after the EndofDay display - temporarily, it appears once the ‘M’ key is pressed. This task extends UIComponent. 

Key Components and Fields

- `layout (Table)`: This is the primary layout manager for this UI component, responsible for organising and structuring sub-components such as labels and images.
- `isVisible (boolean)`: A flag indicating whether the UI component is currently visible or hidden.
- `game (MainGameScreen)`: A reference to the main game screen, enabling interactions with the game's controls, such as pausing or resuming when the display is shown.
- `characterImage (Image)`: Stores the graphical representation of the mysterious character presenting the moral decision.
- `question (String)`: The text that holds the moral dilemma or question presented to the player.
- `timerLabel (Label)`: Displays a countdown or time remaining for the player to make a decision.
- `startTime (long)`: Tracks the start time when the moral decision screen is activated.
- `DEFAULT_TIMER (long)`: Sets the default countdown time to 10 seconds, measured in milliseconds.
- `remainingTime (long)`: Tracks the time remaining for the player to make a decision, updated in real-time during the countdown.

Constructor

- `MoralDecisionDisplay()`: Initialises a new instance of the class. It calls the parent constructor (`super()`) to ensure any necessary setup from the superclass is handled. The constructor retrieves a reference to the current game screen via `ServiceLocator.getGameScreen()` and sets the initial visibility state of the display to `false`, ensuring the display is hidden when first created.

Method

- `create()`: Initialises the UI layout by creating a table, adding a background, setting up labels, images, and buttons, and adding a timer. Adds an event listener to trigger the visibility of the moral decision screen.
- `initialiseUI()`: Adds a title label to the layout with a custom style.
- `updateTimerLabel(Label timerLabel, long remainingTime)`: Updates the timer label with the remaining time in seconds, formatting it as "Timer: Xs".
- `setQuestion(String question)`: Sets the question text for the moral decision prompt and returns `true` to confirm the update.
- `show()`: Makes the moral decision screen visible, pauses the game, and resets the start time and the timer to the default value.
- `hide()`: Hides the moral decision screen and resumes the game.
- `toggleVisibility(int day)`: Toggles the visibility of the moral decision screen based on its current state. If visible, it hides the screen, and if hidden, it shows the screen.
- `getVisible()`: Returns the current visibility status of the moral decision screen (`true` if visible, `false` if hidden).
- `update()`: Clears the layout and recreates the UI. If the screen is visible, it updates the remaining time on the timer. If the timer reaches zero, the screen is hidden.
- `draw(SpriteBatch batch)`: The drawing functionality is handled by the stage, so this method doesn't implement any custom drawing.
- `setStage(Stage stage)`: A placeholder method to set the stage, allowing integration with the UI system.

![Screenshot 2024-09-11 at 9 57 09 pm](https://github.com/user-attachments/assets/68512ead-914c-4f3a-90d4-c6e433572810)


# **UML**
UML diagram of MoralDecisionDisplay


<img width="255" alt="Screenshot 2024-09-11 at 9 52 16 pm" src="https://github.com/user-attachments/assets/ebd8f59b-09d1-4817-9d76-dfc9bbd08fce">


