# Station System
The stations in the game are the components which the character can interact with items which are held in their inventory. Stations can hold items that the player gives to it, but certain stations can only hold certain items. For now, we have 3 stations, but may add more as development continues

**Bench:**  ![bench](https://github.com/user-attachments/assets/f6550b6a-c415-4a11-896e-3ca9976e1c58)

**Oven:**  ![oven](https://github.com/user-attachments/assets/3750d4da-835f-4183-898c-5d3069be36ab)

**Stove:**  ![stove](https://github.com/user-attachments/assets/ff691f59-32c8-4f21-8cfd-635e35ff129b)

## StationFactory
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

This creation code is called in the ForestGameArea.java, which is where we spawn our entities. 


## **StationItemHandlerComponent**

This is where interaction with the station & items will work. Ultimately the core functionality of how this will be implemented will be up to other teams, but the core components for manipulating and tracking items stations are present here. 
 
Each station utilizes this component to have a corresponding list of acceptable items, as well as return values for what the station is currently holding, or modifying what is being held. 

TODO: Still need to update the StationItemHandlerComponent to consider items after a certain time has passed to handle when food has been cooked or overcooked, but this timer is being coded by other teams. 
