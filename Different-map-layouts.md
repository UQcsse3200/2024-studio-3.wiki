
The first week of this sprint we have not pushed that much code and made PRs since we were mostly in the planning stage of how we were going to implement the feature. In addition, we were waiting on another teams to fix issues with the game before starting the make PRs of new features since that is what we agreed on the week we started sprint 3. This is what we were working on:

# Different ideas for implementation

1. I’m thinking of implementing different map layouts for each level using a switch case statement in the TerrainFactory class. The idea is to have the method take the level number as an argument, and based on that, the switch case would define the layout for each level.

2. I was also considering using separate class that inherits from a common Terrain interface or abstract class. Instead of a switch case in the TerrainFactory, I could create specific classes like Level1Terrain, Level2Terrain, etc., each with its own implementation of the generateLayout method. The TerrainFactory would then instantiate the appropriate class based on the level number. 

3. One last idea was using a text file to handle map layouts, where each level's terrain is represented in a simple format, like a grid of characters. The tutor helped us come up with this idea. The TerrainFactory could read this file and interpret each symbol as a different terrain type—like # for walls, . for open space, or ~ for water. This approach would keep the game logic separate from the layout design, allowing me to edit or add new levels just by modifying the text file, without touching the code. It also gives me the flexibility to easily visualize and design levels by hand. Plus, parsing a text file is relatively straightforward, and the simplicity of the format would make it quick to load and manage within the game.


# Different layouts implemented
It was decided that we would implement 5 stages of the game all with different map layouts. The idea is that as the stages progress, the difficulty of the game would increase. This implemented through the increased prevalence of different ingredients and stations requiring more complex recipes for the player to create.

Here you will see the [stations](https://github.com/UQcsse3200/2024-studio-3/wiki/General-Stations-Overview) and [recipes](https://github.com/UQcsse3200/2024-studio-3/wiki/Recipe) required for each day. Further recipe information can be seen in the [Ingredient Station](https://github.com/UQcsse3200/2024-studio-3/wiki/Ingredient-Stations) wiki page. There will also be a description of the purpose of the day, and an image of the final map design of that day after it has been completed.


# Day 1
This is the first day the player will play on, so is made to be as simple as possible so that the player can learn the basics of the game. Only one meal is required, and minimal stations are provided.

**Stations required:**
1. Cutting board 
1. Tomato basket 
1. Cucumber basket
1. Lettuce basket

**Recipes:** 
1. Salad - cut up tomato, cucumber & lettuce 

<img width="481" alt="Screenshot 2024-10-03 at 11 06 37 am" src="https://github.com/user-attachments/assets/cbe5e93c-7a0c-4172-a311-8e5acd3df4d9">
<img width="479" alt="Screenshot 2024-10-03 at 11 06 56 am" src="https://github.com/user-attachments/assets/af6c75e5-21ff-4c01-8d17-e07f8ac08bc1">

## Evaluation 

- Simplified map layout to accomodate newer players unfamiliar with how to play the game
- More open and free map design

# Day 2
This day aims to up the ante by getting players to manage different types of dishes and making the ingredients for the right one.

**Stations required:**
1. Cutting board
1. Tomato basket 
1. Cucumber basket
1. Lettuce basket 
1. Banana basket
1. Strawberry basket

**Recipes:**
1. Salad - cut up tomato, cucumber & lettuce
1. Fruit salad - cut up banana & strawberry

<img width="478" alt="Screenshot 2024-10-03 at 11 07 27 am" src="https://github.com/user-attachments/assets/e4225374-6cf3-4c2e-a07c-124baee492af">
<img width="480" alt="Screenshot 2024-10-03 at 11 07 37 am" src="https://github.com/user-attachments/assets/31c7e0a9-8975-4056-864c-f3f1d57033d7">

## Evaluation 

- Still relatively simple and easy layout for new players
- Slight increase in difficulty with stations and ingredients more spread out from each other 
- More stations and recipes

# Day 3
This day builds off day 2 by getting the user to both juggle multiple dishes, while also learning the cooking mechanic.

**Stations required:**
1. Oven 
1. Frying pan
1. Cutting board 
1. Fridge 
1. Tomato basket 
1. Cucumber basket 
1. Lettuce basket
1. Fire extinguisher

**Recipes:**
1. Salad - cut up tomato, cucumber, lettuce
1. SteakMeal - cut up tomato and cucumber, put cut up ingredients in oven. Beef on frying pan

<img width="477" alt="Screenshot 2024-10-03 at 11 10 26 am" src="https://github.com/user-attachments/assets/c46f2ff9-afb9-4797-a423-dc6b42afd91f">
<img width="476" alt="Screenshot 2024-10-03 at 11 10 36 am" src="https://github.com/user-attachments/assets/b228d719-d778-4763-863c-62a95d42abd1">

## Evaluation 

- Oven and ingredient strategically placed as far as possible from each other
- Increased difficulty with more eccentric map layout

# Day 4 
Day four is introducing new meals and the blender which hasn't been introduced beforehand. This should be easier then day 3, but will help the player relax a bit before Day 5.

**Stations required:**
1. Blender (for acai bowl, not sure if required, could use cutting board instead)
1. Cutting board
1. Banana basket
1. Strawberry basket 
1. Acai basket
1. Fridge - Chocolate 

**Recipes:**
1. BananaSplit - cut up banana, strawberry and chocolate
1. AcaiBowl - cut up or blended up (?) acai and banana
1. FruitSalad - cut up banana and strawberry

<img width="472" alt="Screenshot 2024-10-03 at 11 10 50 am" src="https://github.com/user-attachments/assets/4a50094d-795c-48f0-932d-44a6d664ed71">
<img width="478" alt="Screenshot 2024-10-03 at 11 10 59 am" src="https://github.com/user-attachments/assets/953bec8c-eb0a-4d51-9557-fc7e7fbd925a">

## Evaluation 

- Cutting board placed as far as possible from ingredients as well as the servery position
- Increased difficulty do to longer travel time

# Day 5
Day 5 aims to truely test the players skills they have gained through playing the game. In this day, every recipe and every station is present. 

**Stations required:**
1. Oven 
1. Frying pan
1. Cutting board 
1. Fridge - Beef 
1. Fridge - Chocolate
1. Tomato basket 
1. Cucumber basket 
1. Lettuce basket 
1. Banana basket 
1. Strawberry basket 
1. Acai basket 
1. Fire extinguisher

**Recipes:**
1. Salad - cut up tomato, cucumber & lettuce
1. SteakMeal - cut up tomato and cucumber in oven & cooked beef from frying pan 
1. BananaSplit - cut up banana, strawberry and chocolate
1. AcaiBowl - cut or blended up (?) acai and banana 
1. FruitSalad - cut up banana and strawberry

<img width="482" alt="Screenshot 2024-10-03 at 11 11 14 am" src="https://github.com/user-attachments/assets/d077adc6-4499-46b6-bed7-841e63378ab8">
<img width="477" alt="Screenshot 2024-10-03 at 11 12 10 am" src="https://github.com/user-attachments/assets/02826a92-3cd4-4da4-937b-431f6a05a5ee">

## Evaluation 

- Drastic increase in number of stations and ingredients
- Addition of more complex recipes
- Maze like path to servery to increase travel time and difficulty

# Map text files
## Initial implementation in sprint 3
We created a `MapLayout` file which loads in the text file in the load function. It is being called in `ForestGameArea` which takes in the level when being initialised to load in the right map. We also create a `Map` class in order to return the arrays when load is being called and the spawning happens in ForestGameArea. We also created 5 .txt files, one for each level there are located in `images/map/....txt`. The load function reads every line of the file and checks with if statements based on the letters to know what needs to be loaded. These are added to arrays which are then accessed in `ForestGameArea` and spawned.
The map for each level is loaded through a text file formatted as follows:
(note: the row that the object begins at corresponds to the row of the file where the text is written)
Benches:
- Xab creates a horizontal bench beginning at column a that is b cells long
- Yab creates a vertical bench beginning at column a that is b cells long

Stations:
- all stations use the same code of Za1 where a is the column and Z is a letter from the following
- b: banana basket
- s: strawberry basket
- u: lettuce basket
- t: tomato basket
- c: cucumber basket
- a: acai basket
- E: stove
- O: oven
- B: beef fridge
- C: chocolate fridge
- G: cutting board
- N: bin
- S: submission window
- F: fire extinguisher

The first 4 lines of the file are ignored.
Example: assets/images/map/map_one.txt

```
Hel
1
3
=
X08 Y07 Y97
S00
Y63 X13
O00
N61
X21 Y32 X70 G70 X50
000
X12 X44 t21 c51 u71
```
## Changes that have been made during sprint 4
This is a UML diagram describing the structure of our code:
![mapLayout_uml_diagram](https://github.com/user-attachments/assets/70ec3e0f-8618-42bb-ab09-abcf614e3080)

Some changes had to be made for MapLayout. The bench tiles were being spawned below the stations and hence were disrupting the functionality of the stations. This had to be fixed by optimising the case/if statement in our code as well as modifying each one of the text file to ensure a working design. This required some collaboration with the stations team in order to figure out the issue and debug it. Some issues were on our end and others were on theirs. Additionally, we had to change the MapLayout load function to optimise overall performance of the game. This was done in collaboration with team 2. We had to make sure that the entities were still spawning correctly after modifying this function. The helper functions were improved. We also had to tweak with the text files. The `BenchGenerator` class also had to be modified when optimising performance (done by team 2 who consulted us). This line of code was used (Changed by Alex from team 2):
` b.addComponent(new ColliderComponent()
                .setAsBoxAligned(new Vector2(1f, endY - startY + 1),
                        PhysicsComponent.AlignX.LEFT, PhysicsComponent.AlignY.BOTTOM));`

We made sure that this integrated well with the rest of our code. We also polished our classes, and deleted BenchLayout (unused) and unused functions. We also deleted the code in TerrainFactory which was there prior to MapLayout when trying to load in the levels in there. Finally, the map designs were modified to ensure that all elements are included. For example, here is level 5:

![Screenshot 2024-10-17 at 10 35 52 AM](https://github.com/user-attachments/assets/b42834ec-1889-4091-88b8-041ff8c94b30)

### Improving the testing 
In the `MapLayoutTest` class we have added some code that checks if the file loaded is read correctly. This is done by checking if the right functions are called using verify and spy as well as using the getters to see if the right level name is returned. We also checked if the different helper functions work properly by checking if the correct stations and bench tiles are created (to be spawned on the map). For the `BenchGeneratorTest` we simply made sure the benches were created properly by checking the array returned by the functions in that class.

