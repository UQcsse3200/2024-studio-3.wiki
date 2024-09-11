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
