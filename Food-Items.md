## General Outline
All food items follow the same basic framework to allow for easier implementation and best comply with the ECS model. All food items stem from a basic template `ItemComponent` which holds the key variables that all food items share, then they have unique variables based on if they are an ingredient or meal item. This allows them all to use a shared factory and reduces complexity if edits have to be made to individual items.
![ItemComponent](https://github.com/user-attachments/assets/e9175087-70dd-4004-93f8-f06cafc1cfb3)

## Ingredients
Each ingredient is initialised in `IngredientComponent` which extends `ItemComponent` and provides unique variables for the ingredient type items. The current ingredients are as follows:
### lettuce
**raw** 
_Source_ https://www.shutterstock.com/da/image-vector/green-cabbage-pixel-art-icon-kale-2127640361

**chopped** 
_Source:_ https://stock.adobe.com/au/images/pixel-art-lettuce-icon-vegetables-vector-sign-for-for-web-mobile-design-and-pixel-games/269812229

### cucumber
**raw** 
_Source:_ https://www.istockphoto.com/vector/pixel-cucumber-vector-illustration-pixel-art-vegetable-cucumber-icon-gm1345130139-423289788

**chopped** 
_Source:_ https://www.alamy.com/vector-pixel-art-cucumber-isolated-cartoon-image362520433.html

### tomato
**raw** 
_Source:_ https://www.vecteezy.com/vector-art/21587303-pixel-art-illustration-tomato-pixelated-tomato-red-tomato-pixelated-for-the-pixel-art-game-and-icon-for-website-and-video-game-old-school-retro

**sliced** 
_Source:_ https://pngtree.com/freepng/pixel-game-fruit-cut-tomatoes_6363035.html


### strawberry
**raw** 
_Source:_ https://www.megavoxels.com/learn/how-to-make-a-pixel-art-strawberry/

**chopped**
_Source:_ https://stock.adobe.com/images/seamless-pattern-with-8-bit-pixel-art-strawberry-uncut-cut-in-half-sliced-isolated-on-white-background-berry-print-for-menu-fabric-jam-juice-perfume-product-cosmetics-package-design/308785964


### chocolate
**raw** 
_Source:_ https://www.vecteezy.com/png/19040585-an-8-bit-retro-styled-pixel-art-illustration-of-chocolate

## Meals