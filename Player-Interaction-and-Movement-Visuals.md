This wiki will outline the design decisions involved with the visualisation of the player movement and interactions. 

- [1. Redesigning the player model](https://github.com/UQcsse3200/2024-studio-3/wiki/Player-Interaction-and-Movement-Visuals/#redesigning-the-player-model)
- [2. Rendering item holding](https://github.com/UQcsse3200/2024-studio-3/wiki/Player-Interaction-and-Movement-Visuals/#rendering-item-holding)


# Redesigning the player model
## Overview
- Redesign the current sprite
- Redraw the sprite in each moving motion

How the image will be uploaded to the game:
![image](https://github.com/user-attachments/assets/bfeafe7a-83dc-489d-95ec-0d62c81960e6)

The new sprite model will use an atlas style function to run through the image and identify each 32x32 sprite within the image.

# Rendering item holding
## Overview
- Drawing the sprite holding each item in a certain manner

