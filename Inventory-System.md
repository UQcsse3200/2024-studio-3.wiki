# Introduction
The inventory system for this game mainly involves the player inventory and implements an InventoryComponent class used to handle storage and retrieval of Items to and from the Inventory. However, this component has been designed to be a flexible general component that can be used for any entity requiring an inventory or storage component of some sort (i.e. stations). Both the general functionality of the InventoryComponent and how it is used specifically for the player inventory are detailed below. 

# General Functionality
InventoryComponent provides similar functionality to an ArrayList of Items, but with additional features, such keeping track of a selected item. Items are stored in an ArrayList in the InventoryComponent, with each element being be initialised to null, which represents empty slots of the inventory.

## Initialising the component
To create a new InventoryComponent, use the following:
`InventoryComponent variable = new InventoryComponent(capacity);`

The capacity parameter specifies the maximum number of Items this component can hold. This will initialise the InventoryComponent to have this many slots, with each slot being initialised to null (empty).

## Methods
The InventoryComponent has many methods. We do not expect all of them to be used, but provided them all to make the component as flexible as possible. For instance, outside of the player, selection functionality will most likely not be used. 

- `getCapacity()`/`setCapacity(capacity)` - get the capacity/set the capacity of the inventory to the given capacity
- `getSize()` - returns the number of items currently in the inventory
- `setSelected(index)` - marks the item at the given index to be the selected item
- `getSelectedIndex()`/`getSelectedItem()` - returns the index of the currently selected item, or the item itself, respectively
- `getItems()` - returns a copy of the underlying ArrayList storing the ItemComponent objects
- ``



