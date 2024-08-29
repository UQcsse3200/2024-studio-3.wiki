# Introduction

This documentation outlines the functionality, integration, and configuration of the CookIngredientComponent and ChopIngredientComponent within the game. These components are responsible for managing the cooking and chopping processes of ingredients, ensuring they are processed correctly according to the game’s mechanics.

The components are responsible for managing the duration of cooking or chopping, determining when these processes are complete, and handling the interaction between different game entities. The components interact with other classes such as IngredientComponent, StationItemHandlerComponent, GameTime, and configuration classes like ChopIngredientConfig and CookIngredientConfig. Additionally, the configuration files ingredientCookTimes.json and IngredientsChopTimes.json provide the necessary data for cooking and chopping times. The following sections provide a detailed overview of each component, its purpose, and its integration within the game.

# Purpose

- **CookIngredientComponent:** Manages the cooking process of ingredients. It tracks the timing when the ingredient has been taken out to update the state to cooked, or if it exceeds the cook time to update the state to burnt. 
- **ChopIngredientComponent:** Manages the chopping process of ingredients. It tracks the duration of chopping, ensures the process is completed, and updates the ingredient’s state to "chopped."

## 1. CookIngredientComponent

The CookIngredientComponent is responsible for managing the entire cooking process of an ingredient within the game. This component works by tracking the cooking duration, determining the cooking status (e.g., raw, cooked, burnt), and updating the ingredient’s state accordingly. The cooking process can vary depending on the type of cooking station (e.g., COOK_TOP, OVEN) and any multipliers that affect cooking speed (e.g., for an oven). The component is designed to integrate with the game's time management system, ensuring that the cooking process reflects the real passage of in-game time.
