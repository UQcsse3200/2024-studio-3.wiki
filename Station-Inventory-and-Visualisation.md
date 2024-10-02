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