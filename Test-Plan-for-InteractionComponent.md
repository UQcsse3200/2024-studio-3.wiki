# Test Environment
* **Framework:** JUnit 4
* _Objects Used:_ InteractionComponent, Entity (mocked)

# Test Cases - Testing InteractionComponent Methods
1. Interaction Component should be a sensor: To verify that the InteractionComponent is a sensor after it has been created.
    Purpose: To ensure that the interaction component does not interfere with where the player can go in the world
    Expected Results: The fixture inside the interaction component should return true when the `isSensor()` function is called