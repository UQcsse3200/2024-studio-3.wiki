These are relating to stations where items are being combined, for example the combining station and how that works. 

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
