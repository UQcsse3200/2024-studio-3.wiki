# Backstory Cutscene Overview

**Table of Contents**

### Introduction

The backstory cutscene introduces the world of the player, a former Michelin-starred chef navigating a dystopian society where humans and animals coexist under strained circumstances. The cutscene sets the emotional and narrative tone for the game, immersing players in their struggles and moral conflicts through sequentially revealed scenes and dialogue. This system guides players through a structured narrative before transitioning into the main gameplay.

### UML

The UML diagram below illustrates the relationships between the classes used to implement the backstory cutscene. 
uml diagram here

### Sequence Diagram

The sequence diagram details the order in which the cutscene advances through text and scenes, based on player input (such as clicking the "Next Scene" button). 

sequence diagram here
## **Usage Summary**

The backstory cutscene system progresses through several steps based on user input. It uses a switch-case structure inside the `advanceCutsceneStep()` method to transition between scenes and text. Each case represents a unique scene in the player's story, with text and images advancing only when the player interacts (e.g., clicking the "Next Scene" button).

For example, the first step of the cutscene displays a visual of a city and the line, *"In the year 2045, the world changed…"* This step is managed by the `advanceCutsceneStep()` method:

```java
java
Copy code
public void advanceCutsceneStep() {
    if (cutsceneStep < cutsceneText.size) {
        String nextText = cutsceneText.get(cutsceneStep);
        textDisplay.setText(nextText);
        textDisplay.setVisible(true);  // Show the updated text
        cutsceneStep++;  // Move to the next step
    } else {
        logger.info("Cutscene completed.");
        textDisplay.setText("The cutscene ends.");
        textDisplay.setVisible(false);  // Hide the text display after the cutscene ends
    }
}

```

Each stage progresses once the player clicks the button, ensuring that they absorb the narrative before moving on.

For example:

- **Scene 1:** A restaurant background with the text, *"You were once an esteemed chef, with a future..."*
- **Scene 2:** A kitchen background as player reflects on *"Animals were once just resources to be cooked and served…"*
- **Scene 3:** The cutscene transitions to a final scene of player in a kitchen with a food critic giving them a 5 star rating, *"You built a reputation for your talent and expertise..."*

### **Key Stages in the Cutscene:**

- **City Scene:** Introduces the world’s collapse, the start of the animal uprising.
- **Kitchen Scene:** Reflects on the uneasy balance between humans and animals in the aftermath.
- **Farm Scene:** Focuses on the actual animal uprising process.
- **Human Graveyard Scene:** Animal standing amongst graveyard of humans amidst the uprising. 
- **Post-Apocalyptic City Scene:** Player standing in the middle of a destroyed semblance of what was the city.
- **Beastly Bistro Scene:** Player and animals standing in front of the new 'Beastly Bistro', what has replaced the Brooklyn Bistro after "The Fall".


## **Storyboard**
Below is a rough storyboard that helped guide the creation of the backstory cutscenes:

<img width="692" alt="Screenshot 2024-10-02 at 3 02 52 am" src="https://github.com/user-attachments/assets/67bab636-cd3e-4a3b-a697-f290c859b830">
<img width="673" alt="Screenshot 2024-10-02 at 3 03 15 am" src="https://github.com/user-attachments/assets/fc287d40-6cf5-4c1c-a59f-06e157f2ff61">

## **Description**

The `BackstoryCutsceneDisplay` class manages the visual and narrative flow of the cutscene. It handles text display, background images, and user interaction (advancing through the cutscene). The `CutsceneTextDisplay` component dynamically updates the text on the screen as the player progresses through the cutscene steps.

The `advanceCutsceneStep()` method ensures smooth transitions between scenes by updating text and background images as the cutscene progresses. Once all steps are complete, the system transitions to the main game.

**Core methods:**

- **setupUI():** Initializes the UI elements, such as text boxes and the “Next Scene” button, which triggers the next step in the cutscene.
- **loadCutsceneText():** Loads the text for each scene from the `BackstoryCutscene` class.
- **advanceCutsceneStep():** Progresses through each step of the cutscene.

```java
java
Copy code
private void setupUI() {
    textDisplay = new CutsceneTextDisplay();
    stage.addActor(textDisplay.getTable());

    // Add the next scene button
    TextButton nextSceneBtn = new TextButton("Next Scene", skin);
    nextSceneBtn.addListener(new ChangeListener() {
        @Override
        public void changed(ChangeEvent event, Actor actor) {
            advanceCutsceneStep();
        }
    });
    table.add(nextSceneBtn);
}
```

Once all steps are completed, the `completeCutscene()` method informs the player that the cutscene is over, and the game transitions to the main gameplay.

## **Coding Choices**

The backstory cutscene is built using an Entity Component System (ECS) architecture to keep the system modular. The use of switch-case logic allows for sequential progression through the cutscene, ensuring that each step (text, image, and UI components) is rendered and removed as needed.

### **Components:**

- **CutsceneTextDisplay:** Responsible for rendering the cutscene text on the screen.
- **Scene Management:** Each scene includes a background image and text, loaded dynamically through the `advanceCutsceneStep()` method.
- **Table Layout:** UI components are managed within a `Table` to ensure consistent positioning and styling.

### **Switch-Case Logic**

The `advanceCutsceneStep()` method uses a switch-case structure to handle the flow of the narrative, ensuring players experience each step in the intended order.

```java
java
Copy code
switch (cutsceneStep) {
    case 0:
        textDisplay.setText("In the year 2045, the world changed...");
        break;
    case 1:
        textDisplay.setText("Humans and animals were forced to coexist...");
        break;
    // Other cases...
}
```

## **Design**

### Introduction

The design of the backstory cutscene system focuses on gradually immersing players into the narrative. It uses minimal UI elements to avoid overwhelming the player, emphasizing the emotional tone of Marcus' backstory. Each scene is accompanied by carefully selected visuals and text to enhance the storytelling experience.

### Cutscene Breakdown

- **Scene 1:** Displays a futuristic city background, introducing the world collapse.
- **Scene 2:** Shows Marcus’ kitchen, where humans and animals now live in an uneasy truce.
- **Scene 3:** The cutscene closes with a somber image of Marcus alone, reinforcing his isolation.

### **Design Justifications**

The backstory cutscene is inspired by effective storytelling techniques seen in narrative-heavy games such as *The Last of Us*, where players are gradually introduced to the character’s internal struggles and the world around them.

### **Design Advantages:**

- **Pacing:** Each step is carefully timed to ensure that players can absorb the narrative before moving on.
- **Visual Cues:** Background images are chosen to match the mood of each scene, enhancing the storytelling.
- **Structured Flow:** The cutscene progresses linearly, ensuring players don’t miss key parts of the story.

These design decisions aim to create an emotionally engaging experience, easing players into Marcus’ complex world and his moral conflicts.

## **Conclusion**

The backstory cutscene offers players a glimpse into the complex world of Marcus Étoile, setting the stage for the game's main narrative. By blending visual storytelling with character-driven text, the system ensures players are fully immersed in the emotional and moral dilemmas they will face throughout the game.