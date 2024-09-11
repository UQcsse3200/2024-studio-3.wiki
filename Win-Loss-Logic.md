# Overview
The Win/Loss logic is an essential mechanic in the game, ensuring players are aware of their success or failure by the conclusion of gameplay. This logic evaluates specific game variables, such as the player’s total money (gold), to determine if a win or loss condition has been met. The mechanic is triggered at the end of each in-game day, checking whether the player has either met their monetary goal (win) or fallen below a minimum threshold (lose). Currently, the check win/loss logic is configured for a one-day long game, i.e. whilst there is a 'GAME_IN_PROGRESS' state outcome in the component's code, at the time of writing it is not currently required to be implemented fully into the win/loss logic (but will be expanded upon in future sprints). 

## Key Features
### CheckWinLoseComponent
The CheckWinLoseComponent is the core class responsible for determining if a player has won or lost. It pulls key variables like the player's gold and compares them against pre-set thresholds.
Win Condition: Triggered if the player's total gold equals or exceeds the win amount.
Lose Condition: Triggered if the player's gold falls below the lose threshold.

### Game Variables
The system pulls relevant variables such as gold, tracked by the CombatStatsComponent.
The player's gold is set in the player.json config, and it updates in real time based on actions like completing an order.

### End-of-Day Check
Win/Loss logic is checked at the end of each day, triggered by the DayNightService. This ensures that players are evaluated daily, and depending on the results, the current one-day long game concludes in either a win or a loss. 

### Cutscene Integration
Upon triggering a win or lose condition, the system displays the appropriate ending through cutscenes.
Good Ending: Triggered when the player wins, showing a positive outcome.
Bad Ending: Triggered when the player loses, showing a negative outcome.

## UML
![win_loss_uml_diagram_updated (1)](https://github.com/user-attachments/assets/d604c00a-b6e4-4ad3-aeb6-521566bcde2c)

## Test Plan
### Testing for a Win
To test for a win, ensure that the player's gold reaches or exceeds the winAmount (set at 55 by default). Follow these steps:

* End of Day: After a set period (representing the end of the day), the bird screen will automatically display.
* Bird Screen: When the bird screen is showing, click "Close."
* Moral Screen: After closing the bird screen, the moral screen will be displayed.
* Win Cutscene: Press "M" to proceed. If your gold is equal to or above the manually set threshold (e.g., 55 gold), the win cutscene will be triggered.
* Exit: The cutscene will remain on screen for 20 seconds before the game exits.

Example Test: Complete sufficient orders to accumulate 55 gold or more. This will trigger the win state and display the win cutscene.

### Testing for a Loss
To test for a loss, ensure that the player's gold falls below the loseThreshold (set at 55 by default). Follow these steps:

* End of Day: After a set period (representing the end of the day), the bird screen will automatically display.
* Bird Screen: When the bird screen is showing, click "Close."
* Moral Screen: After closing the bird screen, the moral screen will be displayed.
* Loss Cutscene: Press "M" to proceed. If your gold is below the manually set threshold (e.g., less than 55 gold), the loss cutscene will be triggered.
* Exit: The cutscene will remain on screen for 20 seconds before the game exits.

Example Test: Fail to complete enough orders to reach 55 gold, ensuring that your gold is below the loseThreshold. This will trigger the loss state and display the loss cutscene.

### Testing Note: Game in Progress
At the moment, the "Game in Progress" state is not functional. Therefore, ensure that the winAmount and loseThreshold are set to the same number during testing to avoid any situation where the player could remain in an "in progress" state. This is particularly important since the game is currently designed to be one day long.

### Additional Testing
WinAmount and loseThreshold can be manually set for testing purposes within the PlayerFactory class (located in the method public static Entity createPlayer(PlayerConfig config)). We conducted tests by manually setting both these numbers to 55 (resulting in a loss), 50 (resulting in a win), and 45 (resulting in a win).