This component allows the player to interact with objects within the game. It utilises 'SensorComponent' to determine whether the player is in the chosen radius for them to be able to interact with this object. Currently, the key bind is set to 'E' for the player to interact, where an 'interact' event is triggered to be used with the relevant station. 

<p align="center">
    <img src="https://github.com/user-attachments/assets/4e94a784-a30b-4801-8380-febaed6a2407" alt="UML class (1)" width="600"/>
</p>

## SensorComponent

### create() Method

Initialises the component. 

```java
@Override
public void create() {
    entity.getEvents().addListener("interactClose", this::onCollisionStart);
    entity.getEvents().addListener("interactLost", this::onCollisionEnd);
    this.interactionComponent = entity.getComponent(InteractionComponent.class);
    super.create();
}
```
### onCollisionStart(Fixture me, Fixture other) Method

Checks if the collision was triggered by the correct 'InteractionComponent' and if the other fixture belongs to the right target layer. If it is within the 'sensorDistance', then the fixture is added to 'collidingFixtures'.

```java
public void onCollisionStart(Fixture me, Fixture other) {
    if (interactionComponent.getFixture() != me) {
        return;
    }
    if (!PhysicsLayer.contains(targetLayer, other.getFilterData().categoryBits)) {
        return;
    }
    if (isWithinDistance(other, sensorDistance)) {
        collidingFixtures.add(other);
    }
    updateFixtures();
}
```
### updateFixtures() Method

Iterates through 'collidingFixtures' and removes fixtures that are now out of the range of the player. It also updates 'closestFixture' and 'closestDistance' to that closest to the sensor.

```java
private void updateFixtures() {
    Set<Fixture> toRemove = new HashSet<>();
    for (Fixture fixture : collidingFixtures) {
        float dist = getFixtureDistance(fixture);
        if (dist > sensorDistance) {
            toRemove.add(fixture);
        } else if (closestDistance < sensorDistance || dist < closestDistance) {
            closestDistance = dist;
            closestFixture = fixture;
        }
    }
    collidingFixtures.removeAll(toRemove);
}
```
## Outline Feature
An outline effect has been added to highlight interactable objects when the player is nearby, giving a clear visual cue. This outline is dynamically applied based on proximity to the object.
The OutlineComponent is responsible for adding and removing an outline effect on interactable objects.

### Dynamic Outline Application in SensorComponent
The SensorComponent now interacts with the OutlineComponent to apply outlines to nearby interactable objects. This improves the visual feedback for the player.
```java
private void addOutlineToFixture(Fixture fixture) {
    BodyUserData userData = (BodyUserData) fixture.getBody().getUserData();
    if (userData != null && userData.entity != null) {
        Entity entity = userData.entity;
        OutlineComponent outline = entity.getComponent(OutlineComponent.class);
        if (outline != null) outline.setOutlined(true);
    }
}

private void removeOutlineFromFixture(Fixture fixture) {
    BodyUserData userData = (BodyUserData) fixture.getBody().getUserData();
    if (userData != null && userData.entity != null) {
        Entity entity = userData.entity;
        OutlineComponent outline = entity.getComponent(OutlineComponent.class);
        if (outline != null) outline.setOutlined(false);
    }
}
```
### Outline Rendering
In the OutlineComponent, the outline is dynamically rendered whenever the object is near the player.

```java
@Override
public void render(SpriteBatch batch) {
    if (isOutlined) {
        addOutline(batch);  // Apply the outline effect
    } else {
        removeOutline(batch);  // Reset to normal rendering
    }
}
```

## PlayerActions

### update() Method

Uses the update method in SensorComponent to check if there are any intractable objects near the player. It then uses 'getClosestFixture' to ensure that the player is able to interact with the closest fixture. 

```java
@Override
public void update() {
  if (moving) {
    updateSpeed();
  }

  // Check for the closest sensor
  interactionSensor.update();
  Fixture interactable = interactionSensor.getClosestFixture();
  if (interactable != null) {
    // This is where we know we can interact with an object
  }
}
```
## KeyboardPlayerInputComponent

### public boolean keyDown(int keycode)

Checks if the player wants to interact with an object by clicking 'E'. If the interaction button is pressed, the 'isInteracting' flag is used freeze the player's movement whilst they are interacting with a station. The player becomes unfrozen 'interactionEnd' is triggered, either by manually pressing E again or the desired item is added to their inventory.

```java
@Override
public boolean keyDown(int keycode) {
  if (keycode == Keys.E) {
    if (isInteracting) {
      entity.getEvents().trigger("interactionEnd");
    } else {
      isInteracting = true;
      entity.getEvents().trigger("interact");
    }
    return true;
  }
  return false;
}
```



## TooltipsDisplay

The `TooltipsDisplay` component provides visual feedback to the player when they are near an interactable object. It displays a tooltip indicating the key to press and the item or object name, ensuring clear interaction cues for players.

### `create()` Method

Initializes the `TooltipsDisplay` component and sets up event listeners for showing and hiding the tooltip.

```java
@Override
public void create() {
    super.create();
    addActors();
    entity.getEvents().addListener("showTooltip", this::showTooltip);
    entity.getEvents().addListener("hideTooltip", this::hideTooltip);
}

### `showTooltip(String tooltipText)` Method

Displays the tooltip with the given text when the player approaches an interactable object.

```java
private void showTooltip(String tooltipText) {
    tooltipLabel.setText(tooltipText);
    table.setVisible(true);
}
```

### `hideTooltip()` Method

Hides the tooltip when no interactable objects are nearby.

```java
private void hideTooltip() {
    tooltipLabel.setText("");
    table.setVisible(false);
}
```
 ### Integration with PlayerActions

The tooltip is triggered in the PlayerActions component based on the player's proximity to interactable objects. When the player is near an interactable object, the tooltip is displayed.

```java

private void updateInteraction() {
    interactionSensor.update();
    Fixture interactable = interactionSensor.getClosestFixture();
    if (interactable != null) {
        String interactionKey = "Press E "; 
        String itemName = "Some Item";  
        entity.getEvents().trigger("showTooltip", interactionKey + ": " + itemName);
    } else {
        entity.getEvents().trigger("hideTooltip");
    }
}
```


