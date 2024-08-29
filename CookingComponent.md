## Introduction
The CookingComponent class is an integral part of the cooking functionality of the game. This class predominantly handles the process of transforming raw or ‘uncooked’ ingredients in a station and consequently cooking that item. Additionally, this class interacts with the base game’s event system to listen for when an item is added and removed from a station.

## Initialising the Component
In order to function, CookingComponent requires an instance of StationInventoryComponent to be attached to the same entity.

`newEntity = new Entity();`

`inventoryComponent = new StationInventoryComponent();`

`newEntity.addComponent(inventoryComponent);`

`cookingComponent = new CookingComponent();`

`newEntity.addComponent(cookingComponent);`

`newEntity.create();`

## Methods
* `create()`
* `update()`
* `addItem(item)`
* `removeItem()`
* `isCooking(`) - returns true if the station is currently cooking items
* `getCookingTime()` - gets the time remaining until the recipe is cooked
* `getTargetRecipe()` - gets the recipe being cooked

