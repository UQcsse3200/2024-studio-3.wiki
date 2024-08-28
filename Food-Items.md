## General Outline
All food items follow the same basic framework to allow for easier implementation and best comply with the ECS model. All food items stem from a basic template `ItemComponent` which holds the key variables that all food items share, then they have unique variables based on if they are an ingredient or meal item. This allows them all to use a shared factory and reduces complexity if edits have to be made to individual items.
![ItemComponent](https://github.com/user-attachments/assets/e9175087-70dd-4004-93f8-f06cafc1cfb3)

## Ingredients
Each ingredient is initialised in `IngredientComponent` which extends `ItemComponent` and provides unique variables for the ingredient type items. The current ingredients are as follows:
### lettuce
Lettuce is one of the ingredients which can be chopped and is used to create meals.<br/>
**raw**<br/> 
![raw_lettuce](https://github.com/user-attachments/assets/0cbbbb9f-d173-4c43-9bb8-7041b1a08f58)<br/>
_Source_ https://www.shutterstock.com/da/image-vector/green-cabbage-pixel-art-icon-kale-2127640361<br/>

**chopped**<br/>
![chopped_image](https://github.com/user-attachments/assets/eca9bb2d-3557-4357-aaf1-ec50cbdb7d46)<br/>
_Source:_ Created by team 6, inspired by:<br/>
https://stock.adobe.com/au/images/pixel-art-lettuce-icon-vegetables-vector-sign-for-for-web-<br/>mobile-design-and-pixel-games/269812229<br/>

### cucumber
Cucumber is one of the ingredients which can be chopped and is used to create meals.<br/>
**raw** <br/>
![raw_cucumber](https://github.com/user-attachments/assets/b24136c6-a34a-4ab7-a7f3-b3639ccdca64)<br/>
_Source:_ 
https://www.istockphoto.com/vector/pixel-cucumber-vector-illustration-pixel-art-vegetable-<br/>cucumber-icon-gm1345130139-423289788<br/>

**chopped** <br/>
![chopped_cucumber](https://github.com/user-attachments/assets/45ae4cec-2ead-4f1a-be4c-9f2a3c9fbc3d)<br/>
_Source:_ Created by team 6, inspired by: <br/>
https://www.alamy.com/vector-pixel-art-cucumber-isolated-cartoon-image362520433.html<br/>

### tomato
Tomato is one of the ingredients which can be chopped and is used to create meals.<br/>
**raw**<br/>
![raw_tomato](https://github.com/user-attachments/assets/e50cf1fc-c4dc-461a-be42-64729881b445) <br/>
_Source:_ https://www.vecteezy.com/vector-art/21587303-pixel-art-illustration-tomato-pixelated-tomato-red-tomato-pixelated-for-the-pixel-art-game-and-icon-for-website-and-video-game-old-school-retro<br/>

**sliced** <br/>
![chopped_tomato](https://github.com/user-attachments/assets/e13f7399-9e66-4bee-8742-d307d4229c86)<br/>
_Source:_ Created by team 6, inspired by: <br/>
https://pngtree.com/freepng/pixel-game-fruit-cut-tomatoes_6363035.html<br/>

### strawberry
Strawberry is one of the ingredients which can be chopped and is used to create meals.<br/>
**raw**<br/>
![raw_strawberry](https://github.com/user-attachments/assets/5b4df222-f152-4f05-ab9a-71dc2e12a566)<br/>
_Source:_ https://www.megavoxels.com/learn/how-to-make-a-pixel-art-strawberry/<br/>

**chopped**<br/>
![chopped_strawberry](https://github.com/user-attachments/assets/d80d7533-2501-42eb-8aac-a72ae29ca0e5)<br/>
_Source:_ Created by team 6, inspired by: <br/>
https://stock.adobe.com/images/seamless-pattern-with-8-bit-pixel-art-strawberry-uncut-cut-in-half-sliced-isolated-on-white-background-berry-print-for-menu-fabric-jam-juice-perfume-product-cosmetics-package-design/308785964<br/>


### chocolate
Chocolate is one of the ingredients which can be chopped and is used to create meals.<br/>
**raw** <br/>
![raw_chocolate](https://github.com/user-attachments/assets/7866b80a-50f0-4dbb-aec5-8ccf4d811066)<br/>
_Source:_ https://www.vecteezy.com/png/19040585-an-8-bit-retro-styled-pixel-art-illustration-of-chocolate<br/>

## Meals
Each meal is initialised in `MealComponent` which extends `ItemComponent` and provides unique variables for the meal type items. The current meals are as follows: