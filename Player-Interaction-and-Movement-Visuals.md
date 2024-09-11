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

The height of the sprite was chosen based on the height of the benches. We wanted the height of the sprite to be just above the benches such that when the sprite walks behind the benches you can still see him.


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
- How the code was implemented to update the sprite on which item to hold

### Option 1
Option 1 shows the sprite holding spherical ingredients above their head.

![image](https://github.com/user-attachments/assets/2ea1273d-5cfa-4518-8b6a-e808ae0fb5f5)

### Option 2
Option 2 shows the sprite holding cylindrical ingredients over one shoulder / held from one arm.
![image](https://github.com/user-attachments/assets/a19cde9f-1e8d-4526-a277-5da03418e113)

### Overview of options
Since different ingredients are better to be portrayed in separate ways (i.e. sliced chocolate on top of the sprite's head instead of in their arms) a combination of both options were used to show the sprite holding different kinds of ingredients.

An example of option 1 being used on spherical ingredients (strawberries)
![image](https://github.com/user-attachments/assets/5a8303cd-77f6-4445-b5d5-470aa95dcedb)

An example of option 2 being used on cylindrical ingredients (fish)
![image](https://github.com/user-attachments/assets/fe336e62-83e0-424e-8383-c5a7cd439529)

### List of items that will be drawn for the sprite to hold:
Ingredients:
- Raw acai
- Chopped acai
- Raw beef
- Cooked beef
- Burnt beef
- Raw banana
- Chopped banana
- Raw lettuce
- Chopped lettuce
- Raw cucumber
- Chopped cucumber
- Raw tomato
- Chopped tomato
- Raw strawberry
- Chopped strawberry
- Raw chocolate
- Chopped chocolate
- Raw fish
- Cooked fish

Meals:
- Acai Bowl
- Banana Split
- Fruit Salad
- Salad
- Steak

Other Items:
- Fire Extinguisher
- Plates (Empty)

### How it was implemented

The change of sprite visualisation was handled through switch cases that check what item is in the first slot of the player's inventory and identifying the item type of it. Once updateLabel has correctly identified the item it updates the sprite on which item to hold.

### Testing
To confirm that the correct animation is used for each movement, the verify function is used to ensure the correct animation is starting. 
e.g.
```
    pac.create();

    pac.animateLeft();
    verify(pac).animateLeft();
    verify(animator).startAnimation("Character_Left");
```