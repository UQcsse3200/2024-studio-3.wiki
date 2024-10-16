There is a button on MainGameScreen which can be clicked to show the list of keybinds in the game.

<img width="386" alt="image" src="https://github.com/user-attachments/assets/310f00b5-9163-4a6f-84e7-a09c17dc7479">


# List of Keybinds

Movement
- `WASD` and `up` `down` `left` `right` - move player

Interactions
- `e` - pick up / put down / interact
- `q` - chop

Screens
- `p` - end day screen
- `ESC` - pause 
- `F1` - debug terminal

Enter
- `enter` - pause
- `enter` - Cutscene skip and scroll
- `enter` - start game after completing tutorial
- `enter` - recipe card display
- `enter` - text display

Dockets:
- `[` `]` - move dockets

Upgrades:
- `L` - Loan upgrade (increases currency)
- `Z` - Dance party upgrade
- `R` - Rage upgrade

# Usage
Add keybind information to `String[] keybindsLabels` in `KeybindsButtonDisplay` class
```Java
private String[] keybindsLabels = {"W - Move Up\nA - Move Left\nS - Move Down\nD - Move Right", "E - Pick Up",
		"Q - Chop", "P - End Day Screen", "O - Pause", "F1 - Debug Terminal", "[ - Move Docket Left",
		"] - Move Docket Right", "L - Loan Upgrade", "Z - Dance Party Upgrade", "R - Rage Upgrade", "0 - Recipe Card"};
```