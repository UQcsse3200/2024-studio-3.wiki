This wiki page is to explain miscellaneous stations which don't fit under combining, ingredients or processing station wiki pages.

# Fire Extinguisher Handler Component

The component allows for the player to interact with the station and if the player does not have a fire extinguisher, then they receive one, and if they already have one, then they hand it back. They interact with this station when they come in interaction range and this station is the closest to the player according to the interaction sensor.

<p align="center">
    <img src="https://github.com/user-attachments/assets/8b3c7ce3-c876-4d1c-ae35-72aebce700f8" alt="UML class (1)" width="600"/>
</p>

The sprites used in the fire extinguisher were taken from:
[Fire Extinguisher Inspiration] (https://www.vecteezy.com/vector-art/21847718-fire-extinguisher-in-pixel-art-style)
[Flame Animation Inspiration](https://depositphotos.com/vector/pixel-art-style-fire-animation-isolated-vector-illustration-set-117684866.html)

Each of these assets were resized and redrawn but heavily inspired by the initial sprites.

The sprite is below:

![Fire Extinguisher](https://github.com/UQcsse3200/2024-studio-3/blob/team3/fire_extinguisher/source/core/assets/images/fireExtinguisher/Fire_Extinguisher.png)

### Fire Animation
The following sprites were used:

![Fire sprite sheet](https://github.com/UQcsse3200/2024-studio-3/blob/team3/fire_extinguisher/source/core/assets/images/fireExtinguisher/atlas/flame.png)


### Handle fire extinguisher
This function and related functions are shown below and it is responsible for determining if the player is holding a fire extinguisher or not and based on that, it gives/returns the fire extinguisher to the player.


    public static boolean handleFireExtinguisher(Fixture fixture, Entity player) {
        if (fixture.getUserData() instanceof Entity parentEntity) {
            // Check if the fire extinguisher is attached
            FireExtinguisherHandlerComponent fireExtinguisher = parentEntity.getComponent(FireExtinguisherHandlerComponent.class);
            if (fireExtinguisher != null) {
                fireExtinguisher.givePutExtinguisher(player);
                return true;
            } else {
                return false;
            }

        } else {
            return false;
        }
    }

The function `handleFireExtinguisher` determines if the fire extinguisher is attached and returns this value for debugging purposes. If it is attached, it then calls `givePutExtinguisher` to give/return the fire extinguisher to the player. 

    public void givePutExtinguisher(Entity player) {
        InventoryComponent inventory = player.getComponent(InventoryComponent.class);
        if (inventory == null) {
            System.out.println("No inventory component found");
            return;
        }
        // Check to see if already holding a fire extinguisher
        boolean hasFireExtinguisher = false;
        int fireExtinguisherIndex = -1;
        ArrayList<ItemComponent> items = inventory.getItems();
        for(int index = 0; index < inventory.getCapacity(); index++) {
            ItemComponent item = items.get(index);
            if (item == null) {
                continue;
            }
            if (item.getItemType() == ItemType.FIREEXTINGUISHER) {
                // Has a fire extinguisher
                hasFireExtinguisher = true;
                fireExtinguisherIndex = index;
                break;
            }
        }

        if (hasFireExtinguisher) {
            // Give back the fire extinguisher
            this.takeExtinguisher(player, fireExtinguisherIndex);
        } else {
            // Give the player the fire extinguisher
            this.giveExtinguisher(player);
        }
    }

`givePutFireExtinguisher` is assumed to be called only if the player has the fireExtinguisheHandlerComponent. This function checks whether the player has a fire extingusiher in their inventory or not. If they do, the `takeExtingusher` function is called with the index of the fireExtinguisher in the inventory, if not then the `giveExtinguisher` function is called.

    private void takeExtinguisher(Entity player, int fireExtinguisherIndex) {
        InventoryComponent inventory = player.getComponent(InventoryComponent.class);
        inventory.removeAt(fireExtinguisherIndex);
    }

`takeExtinguisher` removes the fireExtinguisher from the player inventory by removing the item at the given element index. It is assumed that this index is correct and no checks are done on it.

    private void giveExtinguisher(Entity player) {
        InventoryComponent inventory = player.getComponent(InventoryComponent.class);
        // Check if the inventory is full
        if (inventory.isFull()) {
            System.out.println("Can't give the player the fire extinguisher since inventory is full");
        } else {
            // Create a fire extinguisher
            ItemComponent fireExtinguisher = new ItemComponent("Fire Extinguisher", ItemType.FIREEXTINGUISHER, 1);
            inventory.addItem(fireExtinguisher);
        }
    }

`giveExtinguisher` add a fire extinguisher item to the player's inventory. If the inventory is full it won't do anything, otherwise is calls the inventory.addItem function to add a new fire extinguisher component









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

# Station Bin Component

Removes the currently held item from the player inventory 

[put video here when main is working I guess] 


![image](https://github.com/user-attachments/assets/52f18653-9de1-4b1e-8339-960974c1d4a0)


```
    public void handleInteraction(InventoryComponent playerInventoryComponent, InventoryDisplay inventoryDisplay, String type) {
        if (playerInventoryComponent.isFull()) {
            ItemComponent item = playerInventoryComponent.getItemFirst();
            playerInventoryComponent.removeAt(0);
            inventoryDisplay.update();
            disposeItem(item);
        }
```
