### Usage
In inventory component: `addGold(int gold)`, `getGold()`

Use in your class:
``` java
public InventoryComponent inventoryComponent;
ServiceLocator.getPlayerService().getEvents().addListener("playerCreated", (Entity player) -> {
    inventoryComponent = player.getComponent(InventoryComponent.class);
});
inventoryComponent.addGold(1);
inventoryComponent.getGold();
```

### Integration
The gold is set from the `player.json` config and updates to the gold are visible on the main game screen.