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

**chopped** <br/>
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

**chopped**<br/>
![chopped_chocolate](https://github.com/user-attachments/assets/59489e5f-9c0d-41b3-afa3-c8969549dea1)<br/>
_Source:_ https://www.alamy.com/vector-pixel-art-chocolate-bar-snack-isolated-cartoon-image362293584.html<br/>

### beef

**raw**<br/>
![raw_beef](https://github.com/user-attachments/assets/d701ff96-50c7-4357-941e-f997a833c0b6)<br/>
_Source:_ https://www.vectorstock.com/royalty-free-vector/pixel-raw-meat-isolated-vector-38080351<br/>

**cooked**<br/>
![cooked_beef](https://github.com/user-attachments/assets/04ca30be-2333-4717-bcc3-e576be1235ba)<br/>
_Source:_ https://www.freepik.com/premium-vector/pixel-art-illustration-steak-pixelated-steak-steak-meat-food-icon-pixelated-pixel_80324805.htm<br/>

**burnt**<br/>
![burnt_beef](https://github.com/user-attachments/assets/8a81fc1b-d254-4228-bf3c-89bdc3bf5d16)<br/>
_Source:_ Team 6<br/>


### fish

**raw**<br/>
![raw_fish](https://github.com/user-attachments/assets/c1c3866f-9164-4780-bb8a-db0350c026ba)<br/>
_Source:_ https://www.vectorstock.com/royalty-free-vector/pixel-raw-meat-isolated-vector-38080351<br/>

**cooked**<br/>
![cooked_fish](https://github.com/user-attachments/assets/16a14cc1-b951-4c20-884c-3b819ac7bd59)<br/>
_Source:_ https://www.vecteezy.com/vector-art/23330805-fried-fish-in-pixel-art-style<br/>

### acai


**raw**<br/>
![raw_acai](https://github.com/user-attachments/assets/481e2def-ee72-4f54-bd51-81fa90a328d9)<br/>
_Source:_ https://www.vectorstock.com/royalty-free-vector/pixel-raw-meat-isolated-vector-38080351<br/>


**chopped**<br/>
![chopped_acai](https://github.com/user-attachments/assets/e0c19ce6-f423-4527-963b-760b84a53630)
_Source:_ https://www.freepik.com/premium-vector/pixel-art-bowl-with-acai-brazilian-food-vector-icon-8bit-game-white-background_35493646.htm<br/>

### banana

**raw**<br/>
![raw_banana](https://github.com/user-attachments/assets/1bf16cc6-4cdf-448d-bb17-13120f308f29)
_Source:_ https://www.megavoxels.com/learn/how-to-make-a-pixel-art-banana/


**chopped**<br/>
![chopped_banana](https://github.com/user-attachments/assets/a9bef657-b0a5-4e3f-b49e-230b2ecc0477)
_Source:_ Team 6



## Meals
Each meal is initialised in `MealComponent` which extends `ItemComponent` and provides unique variables for the meal type items. The current meals are as follows:

### Fruit Salad
![fruit_salad](https://github.com/user-attachments/assets/b06d2b96-0b83-48ef-8c2c-c98b3da87498)<br/>
_Source:_ https://au.pinterest.com/pin/fruit-salad--666814288574232575/<br/>

### Acai Bowl
![acai_bowl](https://github.com/user-attachments/assets/5fb36696-9010-4ddf-9808-8c188531cdae)<br/>
_Source:_ https://www.freepik.com/premium-vector/pixel-art-bowl-with-acai-brazilian-food-vector-icon-8bit-game-white-background_35493646.htm<br/>

### Salad
![salad](https://github.com/user-attachments/assets/3749b9c3-6fa1-4a68-8922-8e7a80d92a7e)<br/>
_Source:_ https://www.alamy.com/vector-pixel-art-mix-salad-isolated-cartoon-image362292890.html<br/>

### Steak Meal
![steak_meal](https://github.com/user-attachments/assets/af782270-ff80-4a93-99ea-c0dcb51d8b2e)
_Source:_ https://www.alamy.com/vector-pixel-art-steak-isolated-image360548322.html

### Banana Split
![banana_split](https://github.com/user-attachments/assets/74e1c8e4-a0dd-4b18-bc5f-333ef544c61f)
_Source:_ https://www.redbubble.com/i/sticker/Pixel-Banana-split-ice-cream-pixel-food-art-by-LittleFoodShop/146978062.EJUG5
