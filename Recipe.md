# INTRODUCTION

This documentation will describe the structure and also the components of the JSON configuration used to define all the recipes in our system. Each recipe is represented as an object that contains the dish name, ingredients, cooking station and also the making time of the dish. ‘DishFactory’ is a factory class that is responsible for creating cooking entities in the game. It loads and manages recipe configurations from the JSON file and provides a method to retrieve recipes based on ingredients provided. This factory handles two config classes which are ‘SingleStationRecipeConfig’ and also ‘MultiStationRecipeConfig’.

## Purpose
The ‘DishFactory’ class loads the recipe configurations from a JSON file into appropriate Java classes and provides a method to retrieve these recipes. This class also included a getter method to get recipes when associated ingredient/s are given. 
JSON file: Recipes are all defined in the JSON file and loaded by ‘DishFactory’ into instances of  ‘SingleStationRecipeConfig’ and ‘MultiStationRecipeConfig’.

## CookingConfig
The cookingConfig class aggregates several recipe configurations into a single, easily accessible object. Each of the recipes is represented by either a ‘SingleStationRecipeConfig’ or ‘MultiStationRecipeConfig’.

<img width="410" alt="image" src="https://github.com/user-attachments/assets/f44c9f9a-63d6-41e1-a644-3c681cff04fb">

## SingleStationRecipeConfig
This class defines the configuration of a simple recipe that only requires only one cooking station - the cutting board station.
MultiStationRecipeConfig: This class extends the ‘SingleStationRecipeConfig’ and defines the configuration of a complex recipe that requires more than one cooking station and the burned time when the ingredient is in the frying pan or oven.

## Creating Recipe
To add a new recipe to the system : Use direct addition by adding a new recipe directly to the JSON file using its specific configuration. Note: if the recipe only requires fryingPan or oven, you can simply put the empty list for cuttingBoard so that the file can still be loaded properly. However, the MultiSationRecipeConfig will be used as this config includes the fryingPan and oven. 

<img width="420" alt="image" src="https://github.com/user-attachments/assets/0484bff9-e571-4dc1-997a-c967dfc17d9b">

## Recipe retrieval method
To retrieve the recipes, we can use getSingleStationRecipes() or multiStationRecipes() method that will return a map of all the recipes based on whether it has more than one cooking station.

<img width="425" alt="image" src="https://github.com/user-attachments/assets/d97684f1-26c9-43bc-9335-d054197a7dc1">

## BASIC RECIPE STRUCTURE
There are several attributes that need to be defined in every recipe so that it can ensure that each of the recipes can be correctly processed and prepared in the game. For dishes that involve more than one cooking station, additional attributes are required. Hence, additional attributes which are optional are required to manage how other ingredients are handled.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-9f11f904-7fff-13c9-98e6-98d031717331"><div dir="ltr" style="margin-left:-30pt;" align="left">
Attribute | Type | Description
-- | -- | --
‘Ingredient’ | List<String> | This is a list of ingredients required for each dish. Each ingredient is represented by a string, for example “banana” or “Strawberry”.
‘makingTime’ | Int | The total time (in seconds) required to complete each dish.
‘cuttingBoard’ | List<String | This is a list of ingredients that need to be processed on a cutting board. The ingredients that are listed in this list will be used at the cutting station.

</div></b>

**OPTIONAL**

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-fabb0b1c-7fff-9829-c607-0141a22085da"><div dir="ltr" style="margin-left:-27pt;" align="left">
Attribute | Type | Description
-- | -- | --
‘fryingPan’ | List<String> | The list of ingredients that need to be cooked using a frying pan.
‘oven’ | List<String> | The list of ingredients that need to be baked or cooked in an oven.
‘burnedTime’ | Int | The time (in seconds) after which the recipe will burn if not removed from the cooking station.

</div></b>

## INTEGRATION WITH JSON
The ‘DishFactory’ is tightly integrated with the JSON configuration files. Each recipe in the JSON file corresponds to either a ‘SingleStationRecipeConfig’ and ‘MultiStationRecipeConfig’ in the game. These configurations are then used to dynamically generate and manage the recipes available to the player.

## CODING STRUCTURE
<img width="417" alt="image" src="https://github.com/user-attachments/assets/2c399102-cca0-4e4d-8f95-1b8ee0cf5f41">

## Summary
‘DishFactory’ serves as the main access point for creating and managing recipes in the game. It loads recipe configurations from a JSON file into Java objects and provides methods to retrieve these recipes based on the ingredients provided. This system allows for easy expansion and management of recipes, ensuring that the game can handle a wide variety of cooking scenarios.
