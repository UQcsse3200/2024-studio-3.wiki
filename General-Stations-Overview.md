# Introduction 
The stations in the game are the components which the character can interact with items which are held in their inventory. Stations can hold items that the player gives to it, but certain stations can only hold certain items. These stations are heavily inspired by Overcooked. Below is a general architecture of of station system, note that StationItemHandler represents the generic for several other similar components
![station drawio](https://github.com/user-attachments/assets/75d93486-e438-4e54-95e4-e82bf9c7d8e6)

![basket_acai](https://github.com/user-attachments/assets/6e745fc7-8010-4843-936d-57db58f81e7c)
![basket_banana](https://github.com/user-attachments/assets/1af78730-b8c9-4db1-ba62-095c2438df96)
![basket_cucumber](https://github.com/user-attachments/assets/5ad9d867-8156-4e2c-91d0-02c69f899065)
![basket_lettuce](https://github.com/user-attachments/assets/1722bba1-c563-4c49-95b8-8b6d2aabbbfc)
![basket_strawberry](https://github.com/user-attachments/assets/1c6c3dd9-8f4b-4a4b-8062-7de75e467b25)
![basket_tomato](https://github.com/user-attachments/assets/1b9136fd-7015-4b0a-8c92-1c0c9b498a1a)

benches
![bottom_shadow](https://github.com/user-attachments/assets/dd6afa11-4f01-4932-88f5-e3d05a149c4c)
![final](https://github.com/user-attachments/assets/709f319f-737c-41d8-bd92-c48a66afb015)
![garbage_bin](https://github.com/user-attachments/assets/587cf08e-8c07-419f-8196-ddb97e522059)
![left_border](https://github.com/user-attachments/assets/b6ae837a-7018-42f3-a20f-2c035ba6b5fc)
![left_corner_shadow](https://github.com/user-attachments/assets/af7f9c69-8944-4a23-917a-ba5bd7aa7185)
![left_shadow](https://github.com/user-attachments/assets/d441ce40-9fc3-4453-8d68-f9bf206b3c40)
![middle](https://github.com/user-attachments/assets/13138cd4-75cc-49c9-b888-f244199aa5ed)
![right_border](https://github.com/user-attachments/assets/47ccd315-2dc0-43ce-a10a-d0917192ef29)
![right_corner_shadow](https://github.com/user-attachments/assets/2a9af2fb-dea2-4b93-9877-ed95606e5a6c)
![shadow_bottom_top](https://github.com/user-attachments/assets/a11057a4-f551-42ae-bae1-bab537c94661)
![single](https://github.com/user-attachments/assets/2fe5fea9-f560-46ca-aa97-318f2cb10df1)
![top](https://github.com/user-attachments/assets/dd016ef0-59b5-410c-ba7b-b1ee52d12f40)
![top_right_corner](https://github.com/user-attachments/assets/8d896595-976a-418f-801d-02dc01078c25)
![top_shadows](https://github.com/user-attachments/assets/3e1ce17b-3613-43dd-97c8-99e7b1422b63)
![vertical](https://github.com/user-attachments/assets/cf10c958-26f8-4e1e-9abd-cc39503e85c5)

chopping board
![choppingboard](https://github.com/user-attachments/assets/e66bb680-9fb5-4854-9f4b-88fa7c94130e)
![choppingboardbench](https://github.com/user-attachments/assets/f0b84e0c-23a0-46f5-88a0-46f06e7a7502)

fridge
![fridge_choc](https://github.com/user-attachments/assets/85299ce0-58e0-4d07-96b9-b58d44063ccf)
![fridge_meat](https://github.com/user-attachments/assets/8ed8d44e-4e11-4e74-b73d-0c9773a432a7)


oven
![oven](https://github.com/user-attachments/assets/04c1af5c-13ef-422f-a8d2-14d1947486ea)

servery animation

![Servery](https://github.com/user-attachments/assets/cb893794-8a43-4dea-9659-38769ee55a2e)

stove
![stove](https://github.com/user-attachments/assets/a3af2cfe-d5ad-4c01-bc53-1b113b9b4a8c)


other
![door](https://github.com/user-attachments/assets/84b04f9e-af4d-4da7-be39-e2fed2d263a3)
![fridge](https://github.com/user-attachments/assets/b3682867-fe56-4a96-ae22-ffa771f3637e)
![glassdisplay](https://github.com/user-attachments/assets/c2bf0a09-cf8b-4055-a119-86cadfed0175)














## Types of Stations
For now, we have 7 stations, but may add more as development continues
### Bench
![bench](https://github.com/user-attachments/assets/f6550b6a-c415-4a11-896e-3ca9976e1c58)
Allows the user to place items down, click J to attempt to combine ingredients, K to rotate items to select one to take
### Oven
![oven](https://github.com/user-attachments/assets/3750d4da-835f-4183-898c-5d3069be36ab)
The oven station will allow the user to cook items such as roast vegetables, must leave item in station for set time to see item updates
### Stove
![stove](https://github.com/user-attachments/assets/ff691f59-32c8-4f21-8cfd-635e35ff129b)
The stove station will allow the player to place either a frying pan or a pot for frying and/or boiling ingredients. Must leave item in station for set time to see item updates
### Fridge
![fridge](https://github.com/user-attachments/assets/d367bf00-27be-4532-87e2-d01468dd8663)
This collection station will allow the user to collect, and store items which require refrigeration. This may include items such as meat or chocolate. 
### Produce basket
![produce crate on bench](https://github.com/user-attachments/assets/2969b33c-d815-48f8-bc8b-cf0387a7fda8)
![produce crate](https://github.com/user-attachments/assets/eb12e59d-9ba2-462b-b513-c3b3422b3786)
This collection station will act as storage for fresh produce that the player can pickup and place back down if required. This could include items such as bananas, lettuce, or cucumbers.

### Cutting board
![cutting board on bench](https://github.com/user-attachments/assets/10c5a5e4-981d-421c-ab22-b77b894bec30)
![cutting board](https://github.com/user-attachments/assets/680e71ca-eb20-42e8-8fa5-ccae347e285b)
This station will allow the player to cut up ingredients to a suitable size dependent on what is required for the recipe. The primary use of this will be cutting fresh produce for salads or smoothies. must leave item in station for set time to see item updates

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


