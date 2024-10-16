This wiki page is to explain miscellaneous stations which don't fit under combining, ingredients or processing station wiki pages.

# Fire Extinguisher Handler Component

The component allows for the player to interact with the station and if the player does not have a fire extinguisher, then they receive one, and if they already have one, then they hand it back. They interact with this station when they come in interaction range and this station is the closest to the player according to the interaction sensor.

<p align="center">
    <img src="https://github.com/user-attachments/assets/8b3c7ce3-c876-4d1c-ae35-72aebce700f8" alt="UML class (1)" width="600"/>
</p>


### Handle fire extinguisher
This function and related functions are shown below and it is responsible for determining if the player is holding a fire extinguisher or not and based on that, it gives/returns the fire extinguisher to the player.

The function `handleFireExtinguisher` determines if the fire extinguisher is attached and returns this value for debugging purposes. If it is attached, it then calls `givePutExtinguisher()` to give/return the fire extinguisher to the player. This is assumed to be called only if the player has the fireExtinguisheHandlerComponent. 

`takeExtinguisher` & `giveExtinguisher` removes and adds the fireExtinguisher from the player inventory by checking & modifying the item at the given element index. It is assumed that this index is correct and no checks are done on it.

There is also a system where flames are spawned (`spawnFlame()`) for the extinguisher to be used on. This hasn't seemed to fully be implemented by team 3 so won't be explained further.


# Station Bin Component

Interacting with the Station Bin Component with `handleInteraction()` will remove the currently held item from the players inventory by calling `disposeItem()`. 

![image](https://github.com/user-attachments/assets/759dbcdc-4924-4cd7-bec4-c1de56d18ca0)
