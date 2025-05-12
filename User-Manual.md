# Introduction
This document is a guidline that includes the required system properties, installation steps and in game instruction by user interface explanations. Rule and Munus brings in a turn-based tactical RPG set in an isometric world. Featuring dice-based mechanics and a behavior-tree AI system, the “King of the Gladiators” adapts to your strategy and becomes an ever-tougher opponent.

# System Requirements
* Minimum Requirements:
   * Processor: Dual-core CPU (2.0 GHz or faster)
   * RAM: 4 GB
   * Graphics Card: Integrated GPU supporting DirectX 10 or OpenGL 3.3
   * Storage: 2 GB free space
   * Operating System: Windows 10 or newer
* Recommended Requirements:
   * Processor: Intel Core i3-9400F
   * RAM: 6 GB
   * Graphics Card: Integrated GPU supporting DirectX 10 or OpenGL 3.3
   * Storage: 2 GB free space
   * Operating System: Windows 10 or newer
   * RAM: 6 GB

# Installation
## Step 1: Install Game Files
1. [RuleAndMunusGame.zip](https://github.com/CankayaUniversity/ceng-407-408-2024-2025-Rule-and-Munus-AI-Based-Game-Development-Project/releases/download/v1.0.0/RuleAndMunusGame.zip)
1. Extract files to local.

## Step 2: Open the Game
1. Open Rule-And-Munus.exe in the extracted folder.

# User Interface
(Screen shots of UI's will be added in time)
## Main Menu
1. First option "Play Game" directs you to "Character Selection"
1. Second option "Settings" directs you to "Settings"
1. Third option "Quit" shuts down the game.

## Settings
1. First option "Music" adjusts the volume of the music.
1. Second option "SFX" adjusts the volume of the sound effects.
1. Third option "Graphic Quality" adjusts the quality of in game graphics.

## Character Attribute Selection
1. Text box "Name" sets the name of your in game character.
1. Drop-down list "Class" sets the class of your in game character.
1. "Attribute Tab" is where you can allocate the initial attribute points as you wish.
1. "Start" button directs you to "In Game" scene.

## In Game (Peace Phase)
### HUD
1. At left top corner, "Stock" bar where the available materials are displayed is located.
1. At right top corner, "Profile" button that directs you to profile tab is located.
1. At right top corner, adjacent to the "Profile", "Health" bar that shows current health is located.
1. At right top corner, adjacent to the "Profile", under the "Health" bar, "Stamina" bar that shows current stamina is located.
1. At bottom, "Next Phase" button that directs you to "War Phase" is located.

### Building
After clicking an unconstructed building following option will be appear on top of the building:
1. "Build" that constructs the building.

Clicking a constructed building following options will be appear on top of the building:
1. "Upgrade" that levels up the corresponding building.
1. "Open" that displays the corresponding building tab.

In Market Building tab:
1. 4 random generated equipments will be displayed.
1. Value of corresponding equipments will be displayed under the each equipments.
1. "Back" button is located on the right top corner of the building tab with an "X" sign.

In Blacksmith Building tab:
1. Equipment slots will be displayed in order.
1. "Craft" button is located near the slots and will be interactable by clicking any slot.
1. Value of craft will be displayed "Craft" button.
1. "Back" button is located on the right top corner of the building tab with an "X" sign.

### Profile

Character Info:
Displays the character’s name, class, and current level.

Attributes:
Core stats such as Strength, Intelligence, Endurance, and more are listed here. These attributes influence your combat abilities and may increase as the character levels up.

Inventory:
Displayed on this profile tab. Crafted items are displayed here as icons arranged in a grid. Hovering over an icon shows a tooltip with the item's name and description (e.g., “Sword: Damage +15”).

Equipped Items:
The current gear the player has equipped is shown here, divided by slots such as Helmet, Body, Legs, Weapon, etc.
Players can drag and drop items between inventory and equipment slots (if supported), allowing dynamic gear swapping.
Statistics Summary:

Total Attack Power
Total Defense
Movement Speed
Critical Hit Rate (if applicable)

"Back" Button:
Located in the upper-right corner of the tab with an “X” icon. Pressing it closes the Profile tab and returns to the main game interface.

## In Game (War Phase)
### Gathering

1. Gathering Button: With this option, our character goes on a mission to gather resources.

### Go to Colesium

1. Go to Colosseum Button: With this button, our gladiator can fight against opponents in the arena.

### Combat Scene

1. Health Bar (Red): Shows your character's life. If it is 0, your character loses.
1. Stamina Bar (Blue): Shows your energy. You need stamina to attack or defend. Every action uses some stamina.
1. Attack Buttons (Attack0 - Attack3): You can do different attacks. Each attack uses stamina and has different power.
1. Defense Buttons (Defence1 - Defence3): You can block or reduce damage from enemies.
1. Arrow Button: Change to arrow mode. In this mode, your character shoots arrows.
1. Move Buttons (<- and ->): Move your character left or right in the arena.
1. Turn Button: After you choose your actions, press this button. Your actions happen, then the enemy plays.

The game is turn-based. You play, then the enemy plays. You must use stamina carefully. If you have no stamina, you cannot attack or defend. Think before you choose.
