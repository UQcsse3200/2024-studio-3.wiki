# Introduction 
The stations in the game are the components which the character can interact with items which are held in their inventory. Stations can hold items that the player gives to it, but certain stations can only hold certain items. These stations are heavily inspired by Overcooked. Below is a general architecture of of station system, note that StationItemHandler represents the generic for several other similar components
![station drawio](https://github.com/user-attachments/assets/75d93486-e438-4e54-95e4-e82bf9c7d8e6)


## Types of StationsStations
For now, we have 7 stations, but may add more as development continues
### Bench
![bench](https://github.com/user-attachments/assets/f6550b6a-c415-4a11-896e-3ca9976e1c58)
Allows the user to place items down
### Oven
![oven](https://github.com/user-attachments/assets/3750d4da-835f-4183-898c-5d3069be36ab)
The oven station will allow the user to cook items such as roast vegetables
### Stove
![stove](https://github.com/user-attachments/assets/ff691f59-32c8-4f21-8cfd-635e35ff129b)
The stove station will allow the player to place either a frying pan or a pot for frying and/or boiling ingredients.
### Fridge
![fridge](https://github.com/user-attachments/assets/d367bf00-27be-4532-87e2-d01468dd8663)
This collection station will allow the user to collect, and store items which require refrigeration. This may include items such as meat or chocolate. 
### Produce basket
![produce crate on bench](https://github.com/user-attachments/assets/2969b33c-d815-48f8-bc8b-cf0387a7fda8)
![produce crate](https://github.com/user-attachments/assets/eb12e59d-9ba2-462b-b513-c3b3422b3786)
This collection station will act as storage for fresh produce that the player can pickup and place back down if required. This could include items such as bananas, lettuce, or cucumbers.

### Blender
![blender](https://github.com/user-attachments/assets/1c5cf189-d03a-4b3e-93cd-92f1291353c2)
![blender resized](https://github.com/user-attachments/assets/2e5cdf6a-ff84-47c6-8c9e-3eda8b55d1e5)
The blender station is used for combining ingredients for certain recipes. This station is required for combining fresh produce into smoothies, gelatos, or acai bowls.

### Cutting board
![cutting board on bench](https://github.com/user-attachments/assets/10c5a5e4-981d-421c-ab22-b77b894bec30)
![cutting board](https://github.com/user-attachments/assets/680e71ca-eb20-42e8-8fa5-ccae347e285b)
This station will allow the player to cut up ingredients to a suitable size dependent on what is required for the recipe. The primary use of this will be cutting fresh produce for salads or smoothies. 

### Submission Station
![Servery Station Animation Sprite Sheet](https://github.com/UQcsse3200/2024-studio-3/blob/team3/Servery-Art-Creation/source/core/assets/images/stations/Servery_Animation/Servery.png)
The submission component is the station where the player can submits an item which will be marked against the criteria given from the selected customer.
This station used an animation to clearly identify where meals need to be submitted by the player. The following sprite map was used:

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
The above code refers to a basic station which does not have any animations. For an station with an attached animation the following code strcuture should be used:
```java
public static Entity createOven() {
    AnimationRenderComponent animator =
            new AnimationRenderComponent(ServiceLocator.getResourceService().getAsset("images/stations/oven/oven.atlas", TextureAtlas.class));
    System.out.println("Adding Oven animation");
    animator.addAnimation("Oven", 0.2f, Animation.PlayMode.LOOP);
    animator.addAnimation("OvenDefault", 0.2f, Animation.PlayMode.LOOP);
    
    
    Entity oven = new Entity()
       
        .addComponent(new PhysicsComponent())
        .addComponent(new ColliderComponent().setLayer(PhysicsLayer.OBSTACLE))
        .addComponent(new InteractionComponent(PhysicsLayer.INTERACTABLE))
        .addComponent(new TooltipsDisplay())
        .addComponent(new StationCookingComponent())
        .addComponent(new StationItemHandlerComponent("oven", new ArrayList<>()))
        .addComponent(new InventoryComponent(1, 0));

    
    oven.scaleHeight(0.64f);
    PhysicsUtils.setScaledCollider(oven, 1f, 1f);

    // Add station reference
    PhysicsComponent physicsComponent = oven.getComponent(PhysicsComponent.class);
    Body body = physicsComponent.getBody();
    body.setUserData(oven);
    oven.addComponent(animator);
    animator.startAnimation("Oven");
    return oven;
  }
```

This creation code is called in the ForestGameArea.java, which is where we spawn our entities.



## **Station Components**
All the stations have their own components, and as such further details of how certain stations are implemented can be seen [here.](https://github.com/UQcsse3200/2024-studio-3/wiki/Station-Components)


