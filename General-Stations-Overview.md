# Introduction 
The stations in the game are the components which the character can interact with items which are held in their inventory. Stations can hold items that the player gives to it, but certain stations can only hold certain items. These stations are heavily inspired by Overcooked. Below is a general architecture of of station system, note that StationItemHandler represents the generic for several other similar components
![station drawio](https://github.com/user-attachments/assets/75d93486-e438-4e54-95e4-e82bf9c7d8e6)



## Types of Stations
For now, we have 9 stations, but may add more as development continues
### [Bench](https://github.com/UQcsse3200/2024-studio-3/wiki/Combining-Stations)
![left_corner_shadow](https://github.com/user-attachments/assets/af7f9c69-8944-4a23-917a-ba5bd7aa7185)
![shadow_bottom_top](https://github.com/user-attachments/assets/a11057a4-f551-42ae-bae1-bab537c94661)
![single](https://github.com/user-attachments/assets/2fe5fea9-f560-46ca-aa97-318f2cb10df1)
![top](https://github.com/user-attachments/assets/dd016ef0-59b5-410c-ba7b-b1ee52d12f40)
![top_shadows](https://github.com/user-attachments/assets/3e1ce17b-3613-43dd-97c8-99e7b1422b63)
![vertical](https://github.com/user-attachments/assets/cf10c958-26f8-4e1e-9abd-cc39503e85c5)
Allows the user to place items down, click J to attempt to combine ingredients, K to rotate items to select one to take
### [Oven](https://github.com/UQcsse3200/2024-studio-3/wiki/Processing-Stations)
![oven](https://github.com/user-attachments/assets/04c1af5c-13ef-422f-a8d2-14d1947486ea)
The oven station will allow the user to cook items such as roast vegetables, must leave item in station for set time to see item updates
### [Stove](https://github.com/UQcsse3200/2024-studio-3/wiki/Processing-Stations)
![stove](https://github.com/user-attachments/assets/a3af2cfe-d5ad-4c01-bc53-1b113b9b4a8c)
The stove station will allow the player to place either a frying pan or a pot for frying and/or boiling ingredients. Must leave item in station for set time to see item updates
### [Fridge](https://github.com/UQcsse3200/2024-studio-3/wiki/Ingredient-Stations)
![fridge_choc](https://github.com/user-attachments/assets/85299ce0-58e0-4d07-96b9-b58d44063ccf)
![fridge_meat](https://github.com/user-attachments/assets/8ed8d44e-4e11-4e74-b73d-0c9773a432a7)
This collection station will allow the user to collect, and store items which require refrigeration. This may include items such as meat or chocolate. 
### [Produce basket](https://github.com/UQcsse3200/2024-studio-3/wiki/Ingredient-Stations)
![basket_acai](https://github.com/user-attachments/assets/6e745fc7-8010-4843-936d-57db58f81e7c)
![basket_banana](https://github.com/user-attachments/assets/1af78730-b8c9-4db1-ba62-095c2438df96)
![basket_cucumber](https://github.com/user-attachments/assets/5ad9d867-8156-4e2c-91d0-02c69f899065)
![basket_lettuce](https://github.com/user-attachments/assets/1722bba1-c563-4c49-95b8-8b6d2aabbbfc)
![basket_strawberry](https://github.com/user-attachments/assets/1c6c3dd9-8f4b-4a4b-8062-7de75e467b25)
![basket_tomato](https://github.com/user-attachments/assets/1b9136fd-7015-4b0a-8c92-1c0c9b498a1a)
This collection station will act as storage for fresh produce that the player can pickup and place back down if required. This could include items such as bananas, lettuce, or cucumbers.

### [Chopping board](https://github.com/UQcsse3200/2024-studio-3/wiki/Processing-Stations)
![choppingboard](https://github.com/user-attachments/assets/e66bb680-9fb5-4854-9f4b-88fa7c94130e)
![choppingboardbench](https://github.com/user-attachments/assets/f0b84e0c-23a0-46f5-88a0-46f06e7a7502)
This station will allow the player to cut up ingredients to a suitable size dependent on what is required for the recipe. The primary use of this will be cutting fresh produce for salads or smoothies. must leave item in station for set time to see item updates

### [Submission Station](https://github.com/UQcsse3200/2024-studio-3/wiki/Processing-Stations)
![Servery](https://github.com/user-attachments/assets/cb893794-8a43-4dea-9659-38769ee55a2e)
The submission component is the station where the player can submits an item which will be marked against the criteria given from the selected customer.
This station used an animation to clearly identify where meals need to be submitted by the player. The following sprite map was used:

### [Bin](https://github.com/UQcsse3200/2024-studio-3/wiki/Miscellaneous-Stations)
![garbage_bin](https://github.com/user-attachments/assets/587cf08e-8c07-419f-8196-ddb97e522059)
Items not wanted by the player can be placed in here, and they will be removed from the game. 

### [Fire Extinguisher](https://github.com/UQcsse3200/2024-studio-3/wiki/Miscellaneous-Stations)
![Fire_Extinguisher](https://github.com/user-attachments/assets/6d30393c-5777-40f0-b722-d75e63914f9d)
The fire extinguisher can be picked up by the player and used to put out fires created from stoves and ovens overheating. 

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


