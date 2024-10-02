# INTRODUCTION 

The Upgrade package consists of several classes that define various upgrades available to the player in the game. Each upgrade is represented as a class that implements the upgrade Interface, ensuring a consistent structure for activating and deactivating upgrades. The purpose of these upgrades is to temporarily alter how the gameplay works such as if a player chooses Upgrades for 'SpeedBoots' then it will increase the player speed for a few seconds. But this will cost them a few gold to be activated. 

# HOW IT WORKS  

Everyday, a penguin will show up once a day. When the penguin shows up, player will be able to click the penguin and it will display the upgrades menu. The menu will show a random upgrades that the player can make. But to be able to activate the upgrades, a certain conditions has to be met. That includes the amount of gold player has or if the player achieve a certain number of order, player will be able to activate the upgrades.

# INTEGRATION AND USAGE 

Activating upgrades : Upgrades can be triggered in response to the player actions or specific game events. Each upgrade listens for specific events via the 'ServiceLocator.getRandomComboService().getEvents()' handler. 

Each upgrade implements conditional logic to check the requirements before the activation. Most of the upgrades will check whether the player has enough amount of gold to activate the upgrades. If conditions are not met, the player will trigger a “Not Enough Gold” display.

Once activated, each upgrade class applies its unique effects, often modifying properties of other game components. The upgrade is automatically deactivated when its duration ends, resetting all the properties into their original state.

'Activate():' Called when the upgrade is triggered. This function will sets the initial values and changes game behavious. 
'Deactivate():' This will revert the changes back to its original states once the upgrade duration ends. 
'Update():' Monitor all the states of upgrades and manage its duration and its effect.

# UML DIAGRAM 

# CONCLUSION 