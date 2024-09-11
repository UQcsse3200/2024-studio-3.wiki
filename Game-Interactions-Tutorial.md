# Table of Contents


# Introduction
The tutorial system is designed to help new players familiarise themselves with key game mechanics such as movement, item interaction, and order management (and later cooking). Through a sequence of structured steps, the tutorial ensures that players are ready to transition smoothly into the main game. The system relies on visual and textual instructions, paired with gameplay actions to advance through the tutorial stages.

## UML

The UML below details the relations between the different classes created to successfully implement the tutorial system. 
![sequence diagram](https://github.com/user-attachments/assets/a0a077ee-825a-480d-84e5-c24147fa6221)
![sequence diagram](https://github.com/user-attachments/assets/15274b72-060e-41fd-a6bc-72e3e089b097)


**really cool diagram**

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