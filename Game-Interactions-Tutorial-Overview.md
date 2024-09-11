# Table of Contents


# Introduction
The tutorial system is designed to help new players familiarise themselves with key game mechanics such as movement, item interaction, and order management (and later cooking). Through a sequence of structured steps, the tutorial ensures that players are ready to transition smoothly into the main game. The system relies on visual and textual instructions, paired with gameplay actions to advance through the tutorial stages.

## UML

The UML below details the relations between the different classes created to successfully implement the tutorial system. 
![sequence diagram](https://github.com/user-attachments/assets/a0a077ee-825a-480d-84e5-c24147fa6221)
![uml](https://github.com/user-attachments/assets/5d656b19-0b6d-4f57-9545-af16987f568e)


## Usage Summary
The tutorial system progresses through different stages based on user input. It uses a **switch-case** structure inside the `advanceTutorialStep()` method to transition between different steps of the tutorial. Each case represents a unique stage of the tutorial, such as learning movement, picking up items, or managing dockets. The tutorial moves to the next step once the player performs the required input action for the current stage.

For example, the first stage of the tutorial teaches movement by checking if any of the movement keys (W/A/S/D) are pressed. This check is handled inside the `update()` method:

```java

if (Gdx.input.isKeyJustPressed(Input.Keys.W) ||
    Gdx.input.isKeyJustPressed(Input.Keys.A) ||
    Gdx.input.isKeyJustPressed(Input.Keys.S) ||
    Gdx.input.isKeyJustPressed(Input.Keys.D)) {
    advanceTutorialStep();
}
```

When a valid input is detected, the system calls `advanceTutorialStep()`, which transitions to the next case in the switch statement, effectively advancing the tutorial.

This process is repeated for each tutorial step, such as:

- **Movement tutorial**: Waiting for movement keys to be pressed.
- **Item pickup tutorial**: Checking for the `E` key press to simulate picking up an item.
- **Order management tutorial**: Waiting for the creation of an order (triggered by `createOrderPressed`) and then checking for the `[ ]` keys to switch between orders.

Each stage only advances once the corresponding action is completed, ensuring players fully understand the mechanic before moving on to the next one.

## Description
The **TutorialScreenDisplay** class is responsible for managing the tutorial flow and rendering UI components. A `TutorialTextDisplay` component handles text-based instructions, which guide the player through each stage of the tutorial.

The `advanceTutorialStep()` method controls the transition between different steps. At each step, the tutorial waits for specific inputs from the player (such as movement, item interaction, or order management), and the corresponding text instructions are displayed on the screen using the `createTextBox()` method, which updates the `TutorialTextDisplay`.

Once the required actions are completed, the tutorial moves to the next stage. When all steps are completed, the `completeTutorial()` method informs the player that the tutorial is over and transitions to the main game.

## Coding Choices

The **Entity Component System (ECS)** architecture is used to keep the tutorial system modular and maintainable. The UI components (like the text display) are added to an entity, making it easy to manage and update.

The tutorial uses a **switch-case** structure to manage the flow between different stages. This approach ensures that each step is completed sequentially and that players are required to perform the necessary actions before moving forward.

Additionally, the `TutorialTextDisplay` component, based on the `TextDisplay` component, handles dynamic text rendering. It updates character-by-character for a more immersive experience, but allows skipping by pressing ENTER.