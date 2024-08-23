The stations in the game are the components which the character can interact with items which are held in their inventory. Stations can hold items that the player gives to it, but certain stations can only hold certain items. For now, we have 3 stations, but may add more as development continues
**Bench:**  
![bench](https://github.com/user-attachments/assets/f6550b6a-c415-4a11-896e-3ca9976e1c58)

**Oven:**  
![oven](https://github.com/user-attachments/assets/3750d4da-835f-4183-898c-5d3069be36ab)

**Stove:**  
![stove](https://github.com/user-attachments/assets/ff691f59-32c8-4f21-8cfd-635e35ff129b)





How interacting with the station will work will depend on what other teams have decided to do, but we have implemented the core components for these teams to utilize and decide for themselves.

Stations are defined within StationFactory.Java

For example to create a new station:
```java
  public static Entity createExample() {
    Entity example = new Entity()
        .addComponent(new TextureRenderComponent("images/stations/example.png"))
        .addComponent(new PhysicsComponent())
        .addComponent(new ColliderComponent().setLayer(PhysicsLayer.OBSTACLE))
        .addComponent(new StationItemHandlerComponent("example", new ArrayList<>()));


    example.getComponent(PhysicsComponent.class).setBodyType(BodyType.StaticBody);
    example.getComponent(TextureRenderComponent.class).scaleEntity();
    example.scaleHeight(1.5f);

    PhysicsUtils.setScaledCollider(example, 0.3f, 0.2f);
    
    return example;
}
```
1. Start with a standard new entity with `TextureRenderComponent`,`PhysicsComponent`,`ColliderComponent`
2. Add a `StationItemHandlerComponent` which allows the station to interact with items






StationFactory is the file which handles the creation of Station's. In here, we have functions which creates stations such as createStove() & createOven() which is called in a spawnStations function in the java file spawning in entities (ForestGameArea.java)
 
StationItemHandlerComponent, which extends on the StationInventoryComponent, handles items being handled with stations. This is called in stationFactory so that created stations have an itemHandler component associated with it that can be called when interacted with. The StationItemHandler considers particular items interacting with the station (modifying and returning the current item stored), with each station having a list of acceptable items. 

TODO: Still need to update the StationItemHandlerComponent to consider items after a certain time has passed to handle when food has been cooked or overcooked. 
