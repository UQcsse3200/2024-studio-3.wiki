End of Day Display by Team 8

# **Description**

The end of day screen is to provide players with a comprehensive overview of their day’s performance as well as prompt a moral decision (that will affect future gameplay). This screen provides key metrics such as the current time of the system, amount of money gained or lost, number of orders fulfilled and unfulfilled. The summary is designed to encourage players to analyse their gameplay, helping them understand how efficiently they can manage orders and customer interactions, as well as make a moral decision that will either aid or hinder the gameplay experience. 

# **EndDayDisplay**

The EndDayDisplay class is intended to display to the player their end of day summary in which a moral decision will also be made. The objective of this task is to stop the player from moving and display a screen once 'p' is pressed. This task extends UIComponent. 

Key Components and Fields

* `layout (Table)`: This is the primary layout manager for this UI component, holding and organizing all the sub-components like labels, buttons, and lists in a structured form.

* `isVisible (boolean)`: A flag to track the visibility state of this component, used to show or hide the UI dynamically based on game events or user interactions.

* `game (MainGameScreen)`: A reference to the main game screen, which allows this component to interact with broader game controls like pausing and resuming the game when this display is shown or hidden.

* `dayEndImage (Image)`: Holds the graphical representation for the day end, such as an image summarizing the events or achievements of the day.

Constructor

* `EndDayDisplay(MainGameScreen game)`: Initializes a new instance of the EndDayDisplay with a reference to the MainGameScreen. This is crucial for integrating with the game’s main functionalities like screen management and inter-component communications.

Method

* `create()`: Sets up the initial UI elements within the layout including the background, images, labels, and lists. It also configures the stage and adds the layout to it, making this component ready for display.

* `initializeUI()`: Configures the UI components like labels for day summaries and lists for customer statuses, adds them to the layout, and sets up interactions like button clicks. It styles and organizes these elements within the layout.

* `setupInputListener()`: Adds input processing to handle user interactions, such as key presses. This is used to toggle the visibility of this UI component through specific key events.

* `show()`: Makes the EndDayDisplay visible and pauses the game, indicating that the end-of-day summary is being displayed. This changes the isVisible state and updates the layout's visibility correspondingly.

* `hide()`: Hides the EndDayDisplay and resumes the game, reflecting that the gameplay is continuing after closing the day’s summary. This toggles the isVisible state and updates the layout's visibility.

* `toggleVisibility()`: Toggles between showing and hiding this UI component, useful for quickly switching its visible state based on user interaction or game events.

* `draw(SpriteBatch batch)`: A method that would handle the drawing of this component if manual drawing was needed. In this setup, drawing is delegated to the stage, so this method might simply ensure integration into the rendering pipeline.

* `setStage(Stage stage)`: Overridden to set the stage for this component, which could be used for testing or when changing the stage context in which this component operates.

<img width="1277" alt="Screenshot 2024-08-29 at 11 40 18 am" src="https://github.com/user-attachments/assets/dbc9924b-2c1f-4e76-aa44-1ea69762aa7a">

# **UML**
UML diagram of EndDayDisplay

<img width="476" alt="Screenshot 2024-08-29 at 11 41 01 am" src="https://github.com/user-attachments/assets/6c882fd7-9ac3-4bbe-93a7-dfd563e00932">

