# Table of Contents

>[Introduction](#Introduction)
>
>
>&nbsp;&nbsp;&nbsp;[Station Animation Controller](#station-animation-controller)
>
>&nbsp;&nbsp;&nbsp;[Ingredient Station Handler Component](#ingredient-station-handler-component)
>
>&nbsp;&nbsp;&nbsp;[Fire Extinguisher Handler Component](#fire-extinguisher-handler-component)
>
>&nbsp;&nbsp;&nbsp;[Station Chopping Component](#station-chopping-component)
>
>&nbsp;&nbsp;&nbsp;[Station Collection Component](#station-collection-component)
>
>&nbsp;&nbsp;&nbsp;[Station Cooking Component](#station-cooking-component)
>
>&nbsp;&nbsp;&nbsp;[Station Item Handler Component](#station-item-handler-component)
>
>&nbsp;&nbsp;&nbsp;[Station Serving Component](#station-serving-component)


# Introduction
Components were developed for all the different types of stations for the game so that code could be generated and seperated into its constituent's parts.
[general uml stuff here prolly?] 

# Station Animation Controller
[stuff here]

[To Top](#table-of-contents)


# Ingredient Station Handler Component 

[To Top](#table-of-contents)

# Fire Extinguisher Handler Component
merge changes done in this wiki page here https://github.com/UQcsse3200/2024-studio-3/wiki/Fire-Extinguisher 
i dont remember what team worked on the fireextinguisher but we should probably just merge our wikis so its all in the same place 

[To Top](#table-of-contents)

# Station Chopping Component
StationChoppingComponent allows for an item within a station to be chopped and the item itself updated to reflect this state. If an item is within a station that supports chopping like the cutting board and blender, then the methods `chopIngredient()` and `stopChoppingIngredient()` will be used when an item is placed in a station or taken out of a station. The structure of this component is quite basic and doesn't act as a brain at all and is simply called through event triggers within that station itself specifically the StationItemHandlerComponent.

[To Top](#table-of-contents)
# Station Cooking Component
StationCookingComponent is highly similar to StationChoppingComponent in that it updates items, however, it is specifically for stations which can cook items like the stove and the oven. Again, this component has 2 methods, `cookIngredient()` and `stopCookingIngredient()`, these are again called from within the StationItemHandlerComponent and called by triggers. Again, the structure of this component is intended to be basic, and simply acts upon what the item handler calls.

[To Top](#table-of-contents)
# Station Collection Component:
StationCollectionComponent acts as a component which enables the player to collect items from a station. This component only has one method which is `collectItem()` this method acts as a layer between the station and the item factory, enabling the creation of new items into the game so that orders can be created. Again this component acts as a layer between that station and the player.

[To Top](#table-of-contents)
# Station Item Handler Component: merge changes done in this wiki page here? 
This is where interaction with the station & items will work. Ultimately the way this will be implemented in the game will be up to other teams, but the core components for manipulating and tracking items stations are present here. 
 
Each station utilizes this component to have a corresponding list of acceptable items, as well as return values for what the station is currently holding, or modifying what is being held. There are functions to adjust or read these values, such as create(), GetType(), hasItem(), isItemAccepted(), giveItem() and takeItem() 




[stuff here]

[To Top](#table-of-contents)
# Station Submission Component
The submission component is the station where the player can submits an item which will be marked against the criteria given from the selected customer.
This station used an animation to clearly identify where meals need to be submitted by the player. It's initialised to retrieve the ticketDetails class so that it can be called to compare against the items submitted by the player.
 
    public void create() {
        entity.getEvents().addListener("Station Interaction", this::handleInteraction);
        bigTicket = ServiceLocator.getTicketDetails();
    }

Interactions with the station are handled by getting the first item in the players inventory and removing it as well as it's associated display, then submitting. 


    public void handleInteraction(InventoryComponent playerInventoryComponent, InventoryDisplay inventoryDisplay) {
        if (playerInventoryComponent.isFull()) {
            ItemComponent item = playerInventoryComponent.getItemFirst();
            playerInventoryComponent.removeAt(0);
            inventoryDisplay.update();
            submitMeal(item);
        }
    }

Then meal submission is handled by retrieving the big ticket info which is further explained in the ticket detail wiki page [here](https://github.com/UQcsse3200/2024-studio-3/wiki/Ticket-Details). As can be seen by the comments, the implementation of how certain edge-cases are still to be determined by other teams. 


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