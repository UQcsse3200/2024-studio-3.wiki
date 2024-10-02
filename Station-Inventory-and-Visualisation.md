# Introduction
Stations use an [InventoryComponent](../wiki/Inventory-System) to hold items placed into the station, but their inventories are displayed differently to the player Inventory. Instead of using an InventoryDisplay component, which is a UI component, they use a InventoryDisplayHoverComponent, which extends a RenderComponent. This component displays items in a station's inventory as small icons hovering above the station itself, as shown in the image below.

![image](https://github.com/user-attachments/assets/f6c50102-ef23-4aa3-b920-f79a162d6473)

_A chopped is lettuce is displayed on the mixing bench (left), and a strawberry is display on the chopping board (right)_

Additionally, another crucial requirement for providing feedback to the player is to display the progress of chopped or cooked ingredients when they are placed on the chopping board or into a cooking station (i.e. oven, stove). To do this, a StationProgressDisplay component is used, which displays a small progress bar when an item placed on a station is being chopped/cooked, so the player can easily determine how close it is to completion. 

![image](https://github.com/user-attachments/assets/1f05944a-27a0-4bfe-ac37-afdeff80f4d0)

_A progress bar being shown for a lettuce ingredient while its being chopped. It is currently at just over 50%_

These two display elements allow the full functionality of stations to be visualised, which is something that was lacking before as previously there were no visual indicators to determine what the stations were doing, apart from seeing that an item disappeared from the player's inventory when placing it into a station. These elements allow the storing and cook/chop functionality of the stations to be visualised, providing important information to the player, as well as making debugging easier during development. 
Further details on how these components work and how to use them are detailed below

# InventoryDisplayHoverComponent

The InventoryDisplayHoverComponent is found in components/player. While this component is mainly used to display station inventories, it is designed so that it can be added to any entity, as long as that entity also has an [InventoryComponent](../wiki/Inventory-System). Note that the entity MUST have an InventoryComponent, otherwise the InventoryDisplayHoverComponent will not work.
(disclaimer: technically, the entity also requires a PhysicsComponent as that is how the position of the entity is determined, which is used to find where to place the item icons). 

To add an InventoryDisplayHoverComponent, use the following:

`entity.addComponent(new InventoryDisplayHoverComponent());`

With this, any items stored in the InventoryComponent of the entity will be displayed as icons above the entity

## Multiple items
If there are multiple items stored in entity's inventory, the item icons will be stacked on top of each other, as shown below:

![image](https://github.com/user-attachments/assets/7cb9c41f-3502-4e72-91d1-c8f8f1e266e1)

_The mixing bench is holding 3 items, which are displayed stacking on top of each other, with the last item placed onto the station being on top_

You may also notice the red border shown on the topmost item icon. This is displayed when there is more than 1 item displayed, highlighting the last item placed into the inventory. This is primarily used to indicate which item will be retrieved next when taking an item out of the station. Since station inventories use a stack-like structure, the next item to take out will be the last item put in (LIFO/FILO). 

The mixing bench is currently the only station supporting this feature as it is the only station that can hold more than 1 item at a time. The mixing bench also has 'rotate' function which allows the player to press the 'k' key when near it to rotate the order of the items stored in its inventory (and thus changing the stack order). This will shift the order the items are displayed by the InventoryDisplayHoverComponent, rotating which item is at the top (i.e. is next to be taken out), allowing the player to take out any item in the mixing bench without having to take out any items placed after it first. This makes interacting with the mixing station quicker and smoother. 

https://github.com/user-attachments/assets/72292580-0cf5-41aa-b786-a8cce1d022ff

_Demo showing placing items into the mixing station and rotating them to change which item you want to take out next_

# StationProgressDisplay

The StationProgressDisplay is found in components/station. To use this component, add it to an entity that has a StationItemHandlerComponent (which is component used in station entities). Note that the entity MUST have a StationItemHandlerComponent, otherwise the StationProgressDisplay will not work.
(disclaimer: like the InventoryDisplayHoverComponent, the entity also requires a PhysicsComponent to determine the position of the entity). 

To add a StationItemHandlerComponent, use the following:
`entity.addComponent(new StationProgressDisplay());`

This component displays a progress bar indicating the chop/cook percentage of the item held in the station. The progress bar will only display if there is an item currently placed in the station inventory, and if the item has a ChopIngredientComponent or a CookIngredientComponent. The display will update as the chop/cook percentage of the item increases, which can be seen in the demo below.

https://github.com/user-attachments/assets/4b1609af-03f6-46e1-a473-157a14a6e331

_Demo showing progress bar advancing as ingredients on the chopping board are processed_ 

As seen in the video, ingredients also save their chop/cook progress, so that if you take the ingredient out of the chopping board and place it back on to it, the progress bar will resume from the place it left off. Additionally, when the ingredient is fully processed (chop level reaches 100%), the progress bar disappears.

## Burning ingredients

For stations that can accept cookable ingredients (currently just the stove), these ingredients have a cook level that exceeds 100%, indicating the item is burning. Once the ingredient reaches a certain cook level threshold above 100%, it becomes burnt.
The behaviour of the progress display for such ingredients differs slightly from choppable ingredients. Once the cook level exceeds 100%, the progress bar will not disappear, and will stay at 100% as the cook level continues to increase. Only once the ingredient is burnt will the progress bar then disappear. 

In a later sprint, a different visual indicator may be added to more clearly show to the player that an item is burning. Some ideas include making the bar turn red as its burning, and possibly making it blink, faster and faster as the item becomes closer and closer to becoming burnt.





