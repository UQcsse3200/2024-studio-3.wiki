# Introduction
The game contains several screen which which each implement libgdx's [ScreenAdapter](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/Screen.html) interface. Screen are responsible for initiating important game services, loading screen resources, drawing the background and UI, rendering the entities, handling input, etc. 

Only one screen is shown at a time and `GDXGame.java` contains functionality for transitioning between screens. Screen transitions are triggered by the current screen. 

Within the base game, there are 3 screens: Main Menu Screen, Main Game Screen, and Settings Screen. The Main Menu Screen is the starting screen.

<p align="center">

<img width="1000" alt="Screenshot 2024-09-11 at 12 01 19 am" src="https://github.com/user-attachments/assets/24f2e1cd-c5d7-49e8-8760-ccf43241b33d">
<img width="1000" alt="Screenshot 2024-09-11 at 12 09 45 am" src="https://github.com/user-attachments/assets/6bca8b25-6ae6-400d-998a-df8b3056440d">
<img width="1000" alt="Screenshot 2024-09-11 at 12 10 12 am" src="https://github.com/user-attachments/assets/f29b5bfd-518a-47c5-91d1-49c93a836a6d">

Screens can also be split into different Game Areas which can be used to create different levels and areas. Read more [here](./Game-Areas)!

# Development of game title screen logo

Logo was designed and developed using [canva](https://www.canva.com/). We decided to go for red theme since we thought it aligned with the title 'beastly'. We browsed through canva and tried different designs until we found we liked and decided on keeping it. 

![Beastly](https://github.com/user-attachments/assets/ad7bdc6a-aa01-49a3-b9df-50850859affe)

# Main screen layout inspiration 

- Large game logo covering half of screen 
- Horizontal row of buttons at bottom of screen
- Large visible buttons

<p align="center">

<img width="1000" alt="Screenshot 2024-09-11 at 12 32 29 am" src="https://github.com/user-attachments/assets/a8aca01c-7515-4d7e-8bc6-a361b5a219e3">

Screenshot taken from [Stardew Valley](https://i.ytimg.com/vi/1Q1MW_u8bOU/maxresdefault.jpg)

# Changing of button style upon hover
Button changes to a red color when hovered over

<p align="center">

<img width="1000" alt="Screenshot 2024-09-11 at 12 36 07 am" src="https://github.com/user-attachments/assets/e2905018-dd09-44f0-aa12-520eb93e8273">

# Spawning aninamls/food items in the background
The images of food and customers have been taken and generated at random. They spin and move around the screen at random positions.
This is achieved by using the Image class to render the images and adding actions to it. It enables us to rotate specified degrees and also to move it from one point to another. The random position and movement is achieved by using a random generating function. For despawning of the objects, we setup a timer that removes any object that has completed its movement.

<img width="1000" alt="Screenshot of main menu" src="https://github.com/user-attachments/assets/c718ccd8-4dbb-434b-a796-54a34aa4a5f1">


# Usage

## Add a new screen 
Create a new screen class, e.g. NewScreen.

``` Java
  public class NewScreen extends ScreenAdapter {
    ...
  }
```

Then, register the new screen in `GDXGame.java` by adding `NEW_SCREEN` to `ScreenType` and modifying `newScreen`:
``` Java
  private Screen newScreen(ScreenType screenType) {
    switch (screenType) {
      ...
      case NEW_SCREEN:
        return new NewScreen(this);
      ...
    }
  }

  public enum ScreenType {
    MAIN_MENU, MAIN_GAME, SETTINGS, NEW_SCREEN
  }
```

## Switch screen
``` Java
  private void switchScreen(GdxGame game, ScreenType screenType) {
    game.setScreen(screenType);
  }
```

## UML Diagram
Below is a UML diagram for MainMenuDisplay. It oulines the functions being used along with the classes it uses. This provides a detailled summary of how we were able to create the main menu screen specifically the spawning of the items in the background.
<img width=1000 alt="uml diagram for main menu display" src="https://github.com/user-attachments/assets/5f664781-1341-4362-ac08-3179aadb04f7">
