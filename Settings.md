The provided game contains support for user settings, which are accessible through the Settings screen.

## Key Components
- `UserSettings`: Contains functionality for loading, storing, and applying settings.
- `SettingsMenuDisplay`: Logic for the Settings screen, which shows how to work with UserSettings.

## Common Questions
**I changed my resolution and now I can't see the game! How do I get back?**

You can manually modify your settings file. This is stored in your **home directory** under `DECO2800Game/settings.json`.
On Windows, this would likely be `C:/Users/[username]/DECO2800Game/settings.json`.
You can manually make changes in the file, or delete it to revert to default settings.

**The game runs too slow on my computer, what should I do?**

The purpose of the settings menu is to let you adjust your graphics to keep the game running smoothly. Try:
- Lowering the FPS cap to 30. This controls how fast the game tries to run.
- Lowering your resolution (if running in fullscreen).

## Update Key Binds
### UserSettings 
Default settings are defined in the Settings class.
```java
public static class Settings {
    /**
     * FPS cap of the game. Independant of screen FPS.
     */
    public int fps = 60;
    public boolean fullscreen = true;
    public boolean vsync = true;
    /**
     * ui Scale. Currently unused, but can be implemented.
     */
    public float uiScale = 1f;
    public DisplaySettings displayMode = null;
    /**
     * Play input key binds
     */
    public String interact = "E";
    public String recipeNavLeft = "[";
    public String recipeNavRight = "]";
  }
```

### SettingsMenuDisplay
The makeSettingsTable method generates a table structure that contains the different fields on the settings page. Create new labels and text fields and place these elements within the table as seen.
```java
private Table makeSettingsTable() {
    // Get current values
    UserSettings.Settings settings = UserSettings.get();

    // Create components
    
    //...

    Label interactLabel = new Label("Interact:", skin);
    interactText = new TextField(settings.interact, skin);

    Label recipeNavLeftLabel = new Label("Recipe Navigate Left:", skin);
    recipeNavLeftText = new TextField(settings.recipeNavLeft, skin);

    Label recipleNavRightLabel = new Label("Recipe Navigate Right:", skin);
    recipeNavRightText = new TextField(settings.recipeNavRight, skin);

    // Position Components on table
    Table table = new Table();

    //...

    table.row().padTop(10f);
    table.add(interactLabel).right().padRight(15f);
    table.add(interactText).width(30).left();

    table.row().padTop(10f);
    table.add(recipeNavLeftLabel).right().padRight(15f);
    table.add(recipeNavLeftText).width(30).left();

    table.row().padTop(10f);
    table.add(recipleNavRightLabel).right().padRight(15f);
    table.add(recipeNavRightText).width(30).left();

    //...

    return table;
  }
```
