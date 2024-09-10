### Usage
In combat stats component: `addGold(int gold)`, `getGold()`, `setGold()`

Use in your class:
``` java
public CombatStatsComponent combatStatsComponent;
ServiceLocator.getPlayerService().getEvents().addListener("playerCreated", (Entity player) -> {
    combatStatsComponent = player.getComponent(CombatStatsComponent.class);
});
// increment player gold on UI
combatStatsComponent.addGold(1);
// get gold
combatStatsComponent.getGold();
```

### Integration
The gold is set from the `player.json` config and changes when adding gold are visible on the main game screen.