This component allows the player to interact with objects within the game. It utilises 'SensorComponent' to determine whether the player is in the chosen radius for them to be able to interact with this object. Currently, the key bind is set to 'E' for the player to interact where an 'interact' event is triggered to be used with the relevant station. 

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





