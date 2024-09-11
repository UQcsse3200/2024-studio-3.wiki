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
In the **TutorialScreenDisplay** class, the UI components are initialised using the `setupUI()` method. This sets up the tutorial box, labels, and images that provide instructions to the player. The tutorial proceeds step-by-step using the `advanceTutorialStep()` method, which is triggered by specific player actions such as pressing movement keys, picking up items, or managing dockets.

For instance, the movement tutorial step waits for the player to press W/A/S/D keys to proceed, and subsequent steps introduce more complex actions like switching dockets with `[ ]`.

The tutorial flow follows these main steps:

1. **Step 1**: Teach movement.
2. **Step 2**: Teach item pickup.
3. **Step 3**: Teach order creation and management.
4. **Step 4**: Completion and transition to the main game.