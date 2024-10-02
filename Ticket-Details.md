
# Introduction

The ticket details is where information of the current order being considered by the player is stored. It keeps track of three details of each ticket: 
1. The order number 
2. The recipe name 
3. The meal and ingredients image with processing icons.
4. The time left on the order 

The ticket details will be retrieved from the Station Serving Component once a submission has been made. Further details of this can be seen [here](https://github.com/UQcsse3200/2024-studio-3/wiki/Station-Components#station-serving-component).

Here is an image below of a list of tickets. In this example, it is the last ticket, Order 1, would be getting saved in TicketDetails. 

<img width="1160" alt="Screenshot 2024-09-11 at 8 04 28 PM" src="https://github.com/user-attachments/assets/8167fcd8-270d-4b21-acc2-24eb73281738">

<img width="115" alt="Screenshot 2024-09-11 at 8 08 28 PM" src="https://github.com/user-attachments/assets/a37038e8-d873-482c-ba03-26d874d0586c">

To go into more detail of the format of values being saved, take the following example: 

currentOrderNumber = "1"

currentMeal = "acaiBowl" 

currentTimeLeft = "24" 



# Usage
The following statements will add a fresh docket on screen:

`entity.getEvents().trigger("createOrder","recipeName");`

Dockets can also be added by using triggers for specific recipe dockets
``` Java
ServiceLocator.getEntityService().getEvents().trigger("createAcaiDocket");
ServiceLocator.getEntityService().getEvents().trigger("createSaladDocket");
ServiceLocator.getEntityService().getEvents().trigger("createFruitSaladDocket");
ServiceLocator.getEntityService().getEvents().trigger("createSteakDocket");
ServiceLocator.getEntityService().getEvents().trigger("createBananaDocket");
```

**Examples of create docket usage:**

receipe name is as per `core/assets/configs/recipe.json`

``` Java
// acaiBowl : 
`entity.getEvents().trigger("createOrder","acaiBowl");`
// steakMeal : 
`entity.getEvents().trigger("createOrder","steakMeal");`
// salad : 
`entity.getEvents().trigger("createOrder","salad");`
```

For type safety, use `RecipeNameEnums` when passing the recipe name argument:

``` Java
// acaiBowl : 
`entity.getEvents().trigger("createOrder", RecipeNameEnums.ACAI_BOWL.getRecipeName());`
// steakMeal : 
`entity.getEvents().trigger("createOrder", RecipeNameEnums.STEAK_MEAL.getRecipeName());`
// salad : 
`entity.getEvents().trigger("createOrder", RecipeNameEnums.SALAD.getRecipeName());`
```

Calling the events - as previously outlined - will create a fresh docket and automatically position it. The docket automatically handles updating its position when another docket is either removed from or added to the screen.


### Sequence Diagram 
![MainGameActions_onCreateOrder](https://github.com/user-attachments/assets/681658e0-5ff2-45a1-9487-95965db45b67)
