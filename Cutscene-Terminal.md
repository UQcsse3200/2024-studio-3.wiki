# Introduction

The cutscene terminal is for developers to run commands while the game is running to jump to specific cutscenes within the game. When visible, the terminal is displayed in the bottom-left of the screen and commands can be typed into the terminal using the keyboard.

The terminal uses the Command Pattern to action entered commands.

## Key Components
1. **Terminal** - Maintains the state of the terminal and actions commands: `Terminal`.
2. **Terminal Input Component** - Processes input and triggers state changes in the terminal:`KeyboardTerminalInputComponent`.
3. **Terminal Display** - Displays the terminal's UI: `TerminalDisplay`.
4. **Command** - Defines actions to be taken when the command is triggered: e.g. `CutsceneCommand`.

# Usage

The terminal can be toggled in and out of view using the `F1` key.

Commands can be triggered by typing into the terminal and pressing `enter`. When the name of the command followed by valid arguments is entered, the command is actioned. As an example, the "cutscene" command accepts the arguments "day2" and "day3". So `cutscene day2` would be a valid command.

Commands must be added to the commands map in `Terminal.java` using `addCommand()`. They are composed of a name and an instance of the `Command` interface.  The following is an example for adding the debug command: 
``` Java
addCommand("cutscene", new CutsceneCommand());
```







