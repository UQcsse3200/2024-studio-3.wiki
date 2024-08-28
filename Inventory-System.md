# Introduction
The inventory system for this game mainly involves the player inventory and implements an InventoryComponent class used to handle storage and retrieval of Items to and from the Inventory (found in components/player/InventoryComponent.java, package: com.csse3200.game.components.player). However, this component has been designed to be a flexible general component that can be used for any entity requiring an inventory or storage component of some sort (i.e. stations). Both the general functionality of the InventoryComponent and how it is used specifically for the player inventory are detailed below. 

# General Functionality
InventoryComponent provides similar functionality to an ArrayList of ItemComponent, but with additional features, such keeping track of a selected item. Items are stored in an ArrayList in the InventoryComponent, with each element being be initialised to null, which represents empty slots of the inventory.

## Initialising the component
To create a new InventoryComponent, use the following:
`InventoryComponent variable = new InventoryComponent(capacity);`

The capacity parameter specifies the maximum number of Items this component can hold. This will initialise the InventoryComponent to have this many slots, with each slot being initialised to null (empty).

## Methods
The InventoryComponent has many methods. We do not expect all of them to be used, but provided them all to make the component as flexible as possible. For instance, outside of the player, selection functionality will most likely not be used. 

- `getCapacity()`/`setCapacity(capacity)` - get the capacity/set the capacity of the inventory to the given capacity
- `increaseCapacity(capacity)` - same as `setCapacity()` but the given capacity must be greater than the current capacity.
- `getSize()` - returns the number of items currently in the inventory
- `setSelected(index)` - marks the item at the given index to be the selected item
- `getSelectedIndex()`/`getSelectedItem()` - returns the index of the currently selected item, or the item itself, respectively
- `getItems()` - returns a copy of the underlying ArrayList storing the ItemComponent objects
- `isFull()`/`isEmpty()` - returns true if the number of items held is at the maximum capacity, or is equal to 0, respectively
- `getItemAt(index)`/`getItemFirst()`/`getItemLast()` - returns the item at the given index, first slot, or last slot respectively
- `find(item)` - returns true if there is an instance of item in the inventory, false otherwise
- `addItem(item)` - adds the item to the first empty slot in the inventory
- `addItemAt(item, index)` - adds the item to the given index (slot) in the inventory, replacing the current item if there is one
- `removeAt(index)` - Removes and returns the item at the given index, if the slot is not empty

The above methods will throw errors if illegal or out of range inputs are provided. More information is provided in the Javadocs in InventoryComponent.java.

# Player Inventory Component
The player uses an InventoryComponent to keep track of the item/s held. Currently, the studio seems to be divided on how many item slots the player's inventory should. The initial plan was to have 2 slots - one for each hand. However, some teams have said they prefer just having a single slot, similar to Overcooked, which is what many of the gameplay mechanics are based off of. Currently, the player inventory is implemented to have just 1 slot. Regardless of what is chosen, the InventoryComponent can handle both options since it was designed to be a flexible size. It also supports increasing the capacity of the inventory if the studio decides to allow upgrading the inventory size.

## Displaying the Inventory
To display the player's inventory, an InventoryDisplay component is used, which extends UIComponent. Currently, the display is quite limited, only displaying the name of the currently held item as text in the bottom left corner of the screen:

![image](https://github.com/user-attachments/assets/f7387f3f-762b-4ea5-bd57-c34051697f6c)

Certain actions in the game will add/remove items from the player's inventory, but this has not been implemented yet, thus only null is displayed above as the currently selected item. Further collaboration with the station team in particular will be required to effectively handle adding items from stations to the player's inventory and vice versa. Additionally, collaboration with the items team will be required to make the inventory display more advanced, such as displaying a box instead with an image of the currently selected item in it.

# UML Class Diagram
The UML Class Diagram provides a visual guide to understanding the conceptual design behind the inventory system component. At this current moment in time, the UML Diagram only serve to represent a surface level of accuracy with the real inventory component. This is due to the fact that not all attributes and operations has been listed on the diagram that is part of the program itself, but rather only a select few as an example. As the studio has not yet reached a general consensus on how the inventory system is expected to operate, the production of a highly accurate UML Diagram is to be delayed since most class attributes and operations have not been finalised.

![image](https://github.com/user-attachments/assets/5082d120-6bf2-406c-a9ef-c4a16f9a251c)

