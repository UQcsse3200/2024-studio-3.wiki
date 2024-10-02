This wiki page is to explain miscellaneous stations which don't fit under the other buckets.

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

# Station Bin Component

Removes the currently held item from the player inventory 
[put video here when main is working I guess] 

```
    public void handleInteraction(InventoryComponent playerInventoryComponent, InventoryDisplay inventoryDisplay, String type) {
        if (playerInventoryComponent.isFull()) {
            ItemComponent item = playerInventoryComponent.getItemFirst();
            playerInventoryComponent.removeAt(0);
            inventoryDisplay.update();
            disposeItem(item);
        }
```
