# Introduction
The scoring system for Beastly Bistro primarily implements the ScoringSystem Component, which is used to generate a customer feedback score based on the meal the customer receives. It takes two parameters, which are the ingredients from the meal the player has made, and the ingredients from the meal which the customer ordered. These are then compared to determine a score. A further detailed explanation of the Scoring System can be found in this page.

# Functionality
The ScoringSystem Component works by iterating through each ingredient within the player's ingredient list, and check if these ingredients are also found within the customer order's ingredient list. If matching ingredients are found, the `matchingIngredients` variable increments. A score between 0 to 100 is calculated by `(matchingIngredients / longerIngredientList) * 100` which provides the percentage accuracy of the player's meal compared to the customer's order.

To simplify the scoring, a scale of 1-5 is to be implemented alongside visual cues (such as an Angry Face for a score of 1 and a Grin Face for a score of 5). This is done by taking the 0 to 100 score and dividing it by 20. While the visual cues have not yet been completed in Sprint 2, the UI component required to display the feature has been made. The visual cues are currently replaced with text.

## Methods
As of Sprint 2, the only factor that dictates the scoring is the accuracy of the order. Future sprints may implement more factors, such as the time it takes for the player to complete the meal, and the outcome of the meal (whether it is cooked properly). Therefore, the ScoringSystem Component currently contains two methods:

- `compareLists(List<String> playerIngredients, List<String> orderIngredients)` - iterates through the ingredients within player's ingredient list. Increments `matchingIngredients` if matches are found between `playerIngredients` and `orderIngredients`. Calculates a score based on the accuracy of the meal.
- `getScoreDescription(int score)` - converts the generated score into a scale of 1-5 (Angry to Grin).

# Scoring System Display
The display for the scoring system uses HoverBoxComponent which tracks the customer's movements as they walk around the store. When the customers initially spawn in, the HoverBoxComponent displays the image of the meal they ordered above their head.

![image](https://github.com/user-attachments/assets/bdf7acb5-9f62-4fb4-9e12-a3d6d1ebe675)

After the player creates a meal and serves it to the customer, the HoverBoxComponent is updated, and the meal image is replaced with a face type (ranging from Angry, Frown, Neutral, Smiling, Happy) to display their satisfaction level with the meal that they received. 

In the image below, a Happy Face is shown after the player submits the correct meal to the NPC.

![image](https://github.com/user-attachments/assets/bc96cf8b-deae-45e7-b5ee-d329f2c69334)

# scoreMeal() Method
The scoreMeal() method, which can be found in StationServingComponent.java, is responsible for calling compareLists() method from ScoreSystem to generate a score, determining the face type to be shown based on the score, and updating the HoverBoxComponent to display the face after the player serves their meal. It is also responsible for incrementing the gold amount the player has, which will be discussed in more detail below.

# Gold Incrementing Logic
The gold amount is updated according to the satisfaction level of the customer and the actual price of the meal that the customer ordered. 

For example, if the player starts with 50 gold, and they serve a customer who ordered a fruitSalad, and the customer is showing a Happy Face, the new gold amount would be (50 (initial gold amount) + 20 (fruitSalad price) + 10 (customer tip) = 80 gold). 

On the other hand, if the player starts with 100 gold, and they serve a customer who ordered a steakMeal, and the customer is showing an Angry Face, the new gold amount would be (100 (initial gold amount) + 40 (steakMeal price) - 10 (customer underpaying) = 130 gold).

The tip/underpay amount is dependent on the face shown:

Angry Face = -10 gold

Frown Face = -5 gold

Neutral Face = 0 gold

Smiling Face = +5 gold

Happy Face = +10 gold

These values can be manually updated or programmed to reflect the game difficulty as the player progresses. The gold incrementation is done through the scoreMeal() method, which also updates the player UI to reflect the updated gold amount.

# Scoring System UML Class Diagram
![image](https://github.com/user-attachments/assets/fefa17a6-2780-4ccb-90ed-755d565efc56)

Here's an explanation of the scoring system UML diagram:
- `Component`: The superclass from which all components inherit. 
- `ScoreSystem`: The component that handles and updates the score of the player based on the combination of ingredients when making a meal.