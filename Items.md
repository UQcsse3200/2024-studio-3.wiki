# Items
## Overview
The items are one of the most fundamental part to most videos games. Within our game, these items will be used to display ingredient and used to make meals and give them to customers. These items are built through the entity-component system using an entity with multiple components which allows the functionality that we need. 
## How to create your own item
Everything starts with a template Item creator which will add the component shown in the image to the empty entity 
![image](https://github.com/user-attachments/assets/916a68de-ebab-4dc5-9175-95f485ccb561)

If you want to create an item, you would create a method (example: createFish()) where you will need to call that template item creator function and add a texture render to load the image and Ingredient Component to give it some functionality. 

![image](https://github.com/user-attachments/assets/8753112b-83fb-46b2-b62b-ebd67997552d)

If you want to add some items together to make a meal which will be servable to the customer, you will do the same thing as an item however use a meal component to give the functionality a meal requires. To get more info on how meal and ingredient component differ, refer to the UML diagram furthur below in the document
![image](https://github.com/user-attachments/assets/ebc34d83-3665-4472-aa04-2882ffbcc25f)
## Components
![image](https://github.com/user-attachments/assets/2d2cc7cb-70e7-421c-ba24-f8a9cde06b46)
The item you want to create will either be a meal or ingredient for the meal. The item components is a template class which has very basic functionality and is utilized by meal and ingredients for it's simplicity.