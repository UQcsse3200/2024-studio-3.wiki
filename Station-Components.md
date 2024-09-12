# Table of Contents

>[Introduction](#Introduction)
>
>&nbsp;&nbsp;&nbsp;[Station Item Handler Component](#station-item-handler-component)
>
>&nbsp;&nbsp;&nbsp;[Ingredient Station Handler Component](#ingredient-station-handler-component)
>
>&nbsp;&nbsp;&nbsp;[Station Animation Controller](#station-animation-controller)
>
>&nbsp;&nbsp;&nbsp;[Station Chopping Component](#station-chopping-component)
>
>&nbsp;&nbsp;&nbsp;[Station Cooking Component](#station-cooking-component)
>
>&nbsp;&nbsp;&nbsp;[Station Collection Component](#station-collection-component)
>
>&nbsp;&nbsp;&nbsp;[Station Serving Component](#station-serving-component)
>
>&nbsp;&nbsp;&nbsp;[Station Meal Component](#station-meal-component)
>
>&nbsp;&nbsp;&nbsp;[Fire Extinguisher Handler Component](#fire-extinguisher-handler-component)


# Introduction
As per the entity component system, a single station entity contains many different components that provide functionality for each different station. Broadly components for stations were developed on, the need for cooking stations, chopping stations, a collection station, and a submission station. These general station types form the development of all of the different components and shape the design of them. 

In general, the components that provide the necessary functionality between the station and the player are the [StationItemHandlerComponent](#station-item-handler-component) used for cooking and chopping stations, or the [IngredientStationHandlerComponent](#ingredient-station-handler-component) used by stations which items can be collected from. 

Additionally, components to facilate cooking, chopping, and collecting items are added to the station. More about these components can be read below in the [Station Chopping Component](#station-chopping-component), the [Station Cooking Component](#station-cooking-component), and the [Station Collection Component](#station-collection-component).

To be able to submit items to customers, the [Station Submission Component](#station-submission-component) is used.

Functionality to provide animations to the stations also exits in the form of the [Station Animation Controller](#station-animation-controller).

Components were developed for all the different types of stations for the game so that code could be generated and seperated into its constituent's parts.
[general uml stuff here prolly?] 


# Station Item Handler Component:
This is where interaction with the station & items will work, and is used in all the station components. The handler handles the manipulation & tracking items within stations, as well as identifying the type of station and keeping track of the allowed ingredients for a given station.

Further functionality which is unique to the type of station will be covered in their corresponding seperated component code which can be seen in the code samples below. 

# Ingredient Station Handler Component 
IngredientStationHandlerComponent is similar to StationItemHandlerComponent in that is enables the interaction between that player and the station entity. Like the item handler component this handles the manipulation and tracking of items within stations, as well as keeping track of the type of station it is. This components publically available methods are `handleInteraction()`, `stationGiveItem()`, and `getType()`. In the order written, these implement the logic for handling item interaction, take the item from the station and return it to the player, and return the type of the station to the caller. Presently, the station simply generates a list of items from an internal list, however, the plan is to implement a list of items that can be received from a specific station, however, that was not within scope from the current sprint.

# Station Animation Controller
[stuff here]


# Station Chopping Component
StationChoppingComponent allows for an item within a station to be chopped and the item itself updated to reflect this state. If an item is within a station that supports chopping like the cutting board and blender, then the methods `chopIngredient()` and `stopChoppingIngredient()` will be used when an item is placed in a station or taken out of a station. The structure of this component is quite basic and doesn't act as a brain at all and is simply called through event triggers within that station itself specifically the StationItemHandlerComponent.

# Station Cooking Component
StationCookingComponent is highly similar to StationChoppingComponent in that it updates items, however, it is specifically for stations which can cook items like the stove and the oven. Again, this component has 2 methods, `cookIngredient()` and `stopCookingIngredient()`, these are again called from within the StationItemHandlerComponent and called by triggers. Again, the structure of this component is intended to be basic, and simply acts upon what the item handler calls.

# Station Collection Component:
StationCollectionComponent acts as a component which enables the player to collect items from a station. This component only has one method which is `collectItem()` this method acts as a layer between the station and the item factory, enabling the creation of new items into the game so that orders can be created. Again this component acts as a layer between that station and the player.

# Station Submission Component
The submission component is the station where the player can submits an item which will be marked against the criteria given from the selected customer.
This station used an animation to clearly identify where meals need to be submitted by the player. It's initialised to retrieve the ticketDetails class so that it can be called to compare against the items submitted by the player.
 
```java
public void create() {
    entity.getEvents().addListener("Station Interaction", this::handleInteraction);
    bigTicket = ServiceLocator.getTicketDetails();
}
```

Interactions with the station are handled by getting the first item in the players inventory and removing it as well as it's associated display, then submitting. 


```java
public void handleInteraction(InventoryComponent playerInventoryComponent, InventoryDisplay inventoryDisplay) {
    if (playerInventoryComponent.isFull()) {
        ItemComponent item = playerInventoryComponent.getItemFirst();
        playerInventoryComponent.removeAt(0);
        inventoryDisplay.update();
        submitMeal(item);
    }
}
```

Then meal submission is handled by retrieving the big ticket info which is further explained in the ticket detail wiki page [here](https://github.com/UQcsse3200/2024-studio-3/wiki/Ticket-Details). As can be seen by the comments, the implementation of how certain edge-cases are still to be determined by other teams. 


```java
public void submitMeal(ItemComponent item) {
    String[] bigTicketInfo = bigTicket.getCurrentBigTicketInfo();
    if (bigTicketInfo[0] != null) {
        logger.info(bigTicketInfo[0]); // order number ("5")
        logger.info(bigTicketInfo[1]); // meal ("tomato soup")
        logger.info(bigTicketInfo[2]); // time left ("32")

        // Call to team 1's function with the big ticket info
        //TBD(item, bigTicketInfo[0], bigTicketInfo[1], bigTicketInfo[2]);
        // remove ticket
        ServiceLocator.getDocketService().getEvents().trigger("removeOrder", -1); // removes the order from the orderaction list
        ServiceLocator.getDocketService().getEvents().trigger("removeBigTicket"); // removes the order from the display list
    } else {
        logger.info("no ticket when submitting"); // team 1 can decide if they want to handle this edge case
        return;
    }
}
```

# Station Meal Component
StationMealComponent is based on the structure of StationItemHandlerComponent, adapted to store more than 1 item in the station inventory due to the current set of defined recipes and to trigger meal creation on the correct items being added by the player. The player will only be able to take MealComponent items from the station currently.

On receiving an item from the player, this component will add the item to the station inventory, making room if required, and then check if the new inventory contains the items for a valid meal. 


```java
public void stationReceiveItem(ItemComponent item, InventoryComponent playerInventoryComponent, InventoryDisplay inventoryDisplay) {
    // increase the capacity of the inventory if needed
    if (this.inventoryComponent.isFull()) {
        this.inventoryComponent.increaseCapacity(this.inventoryComponent.getCapacity() + 1);
    }
    this.inventoryComponent.addItemAt(item, this.inventoryComponent.getSize());
    playerInventoryComponent.removeAt(0);
    
    // processes a meal from the station inventory if possible
    if (this.inventoryComponent.getSize() > 1) {
        this.processMeal();
    }
}
```

If a valid meal exists, as defined by recipes.json, this meal is created by processMeal() (by removing the relevant items from the station) and returned to the station inventory.


```java
private void processMeal() {
    List<String> possibleRecipes = mealFactory.getRecipe(this.inventoryComponent.getItemNames());
    
    if (!possibleRecipes.isEmpty()) {
        // get first valid recipe
        // String currentRecipe = possibleRecipes.getFirst();
        List<IngredientComponent> ingredients = new ArrayList<>();

        // process items to be IngredientComponents
        for (int index = 0; index < this.inventoryComponent.getCapacity(); index++) {
            ItemComponent item = this.inventoryComponent.getItemAt(index);
            if (item != null) {
                this.inventoryComponent.removeAt(index);
                ingredients.add((IngredientComponent) item);
            }
        }
        
        // create and return the first possible meal
        MealComponent meal = new MealComponent(possibleRecipes.getFirst(), ItemType.MEAL, 0, ingredients, 0);
        this.inventoryComponent.addItem(meal);
    }
}
```

On a player reaching for an item from the station, a check is done for if a meal exists in the station inventory -- if true, the meal component is given to the player.


```java
public void stationGiveItem(InventoryComponent playerInventoryComponent, InventoryDisplay inventoryDisplay) {
    // check if there is a meal in the inventory
    int mealIndex = this.mealExists();
    
    if (mealIndex > 0) {
        // item swapping
        ItemComponent item = inventoryComponent.getItemAt(mealIndex);
        playerInventoryComponent.addItemAt(item,0);
        
        // Remove single item in station
        this.inventoryComponent.removeAt(mealIndex);

        entity.getEvents().trigger("interactionEnd");
    }
}
```

# Fire Extinguisher Handler Component
This is for team 3 to do themselves. 
merge changes done in this wiki page here https://github.com/UQcsse3200/2024-studio-3/wiki/Fire-Extinguisher 
i dont remember what team worked on the fireextinguisher but we should probably just merge our wikis so its all in the same place 

This was pasted at the bottom for some reason, but it seems apt to put here instead I guess. 

When a food item is cooked, it a new static function is called in the GameArea class:


    protected void spawnFlame(String type) {
        GridPoint2 flamePos = new GridPoint2(staticX,staticY + 1);
        Entity flame = StationFactory.createFlame();
        spawnEntityAt(flame, flamePos, false, false);

        GridPoint2 fireExtinguisherPos = new GridPoint2(staticX, staticY);
        Entity fireExtinguisher = StationFactory.createFireExtinguisher();
        spawnEntityAt(fireExtinguisher, fireExtinguisherPos, false, false);

This function is called through an event listener with the key: "SpawnFlame". It will then spawn a flame at the current `staticX` and `staticY` position already set.

[To Top](#table-of-contents)