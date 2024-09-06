This wiki will outline the design decisions involved with the implementation of the new sprite, the visualisation of the player movement and interactions. 

- [1. Redesigning the player model](https://github.com/UQcsse3200/2024-studio-3/wiki/Player-Interaction-and-Movement-Visuals/#redesigning-the-player-model)
- [2. Visualisation of player movement](https://github.com/UQcsse3200/2024-studio-3/wiki/Player-Interaction-and-Movement-Visuals/#visualisation-of-player-movement)
- [3. Visualisation of player item holding](https://github.com/UQcsse3200/2024-studio-3/wiki/Player-Interaction-and-Movement-Visuals/#visualisation-of-player-item-holding)


# Redesigning the player model
## Overview
- Redesign the current sprite
- Choosing what size to render the sprite as

Image of the new sprite

![image](https://github.com/user-attachments/assets/5dd2939b-aebf-49ba-a1dc-d38395cdb9a8)

Talk about what height we chose the sprite to be
- we wanted the height to be just above the benches
- (include an image of the sprite next to benches)
- reasoning?

# Visualisation of player movement
## Overview
- Redraw the sprite in all adjacent motion (in the sense of a 3x3 area)
- The sprite renders moving up, down, left, right, and diagonally

What the uploaded image of movement looks like
![image](https://github.com/user-attachments/assets/bfeafe7a-83dc-489d-95ec-0d62c81960e6)

The new sprite model will use an atlas style function to run through the image and identify each 32x32 sprite within the image.

# Visualisation of player item holding
## Overview
- Drawing the sprite holding each item in a certain manner
- The decisions made to draw the sprite holding it in this manner
- What items will be rendered on the player

### Option 1
Show image of sprite holding it in front

### Option 2
Show image of sprite holding it on top of head

List of items that will be drawn/rendered on top of the sprite:
Ingredients:
Acai
Raw
Chopped
Beef
Raw
Cooked
Burnt
Banana
Raw
Chopped
Lettuce
Raw
Chopped
Cucumber
Raw
Chopped
Tomato
Raw
Chopped
Strawberry
Raw
Chopped
Chocolate
Raw
Chopped
Fish
Raw
Cooked

Meals:
Acai Bowl
Banana Split
Fruit Salad
Salad
Steak

Other Items:
Fire Extinguisher
Plates (Empty)

