# Introduction
The inventory system for this game mainly involves the player inventory and implements an InventoryComponent class used to handle storage and retrieval of Items to and from the Inventory (found in components/player/InventoryComponent.java). However, this component has been designed to be a flexible general component that can be used for any entity requiring an inventory or storage component of some sort (i.e. stations). Both the general functionality of the InventoryComponent and how it is used specifically for the player inventory are detailed below. 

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





