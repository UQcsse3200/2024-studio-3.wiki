# Cutscenes
## Overview
The cutscenes feature incorporates all 'cinematic' events which happen in the game due to the player reaching a good or bad ending or some other unique event happening. There is currently one implemented cutscenes with two variations, one for a good ending and one for a bad ending.

## Implementation
The cutscenes work by being called from the main game space and spawning a unique, scripted NPC who moves down the left side of the play area. A textbox is then created which holds dialogue indicating whether the player has gotten a good or bad ending.

### Boss fire/raise ending

<img width="167" alt="Screen Shot 2024-09-11 at 9 34 49 pm 2" src="https://github.com/user-attachments/assets/a8ae700a-68fa-4ff5-b87c-662f7711830f">

<img width="174" alt="Screen Shot 2024-09-11 at 9 35 02 pm 2" src="https://github.com/user-attachments/assets/1dd2a9dd-b28c-4ede-b69e-e7f81d285415">

Pig Boss NPC who appears during the cutscene

<img width="597" alt="Screen Shot 2024-09-11 at 9 35 45 pm 2" src="https://github.com/user-attachments/assets/d89cfa99-bf44-442a-9ebd-5ac61c3c3523">

triggerFiredEnd triggers the fired ending. It uses the spawnBoss() 

<img width="576" alt="Screen Shot 2024-09-11 at 9 36 05 pm 2" src="https://github.com/user-attachments/assets/b5b562b7-7b3f-4c68-9973-432f3a9bff91">

raise ending is the good variation of the current ending.


