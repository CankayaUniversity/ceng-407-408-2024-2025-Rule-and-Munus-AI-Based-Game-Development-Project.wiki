
# 1. INTRODUCTION 
## 1.1 Version Control 
| Version No | Description of Changes| Date |
| --- | --- | ---|
| 1.0 | First Version |March 28, 2025|

## 1.2 Overview 
This document is a guideline to the users that are chosen as testers and developers of the project itself.

## 1.3 Scope 
The scope of the document is determining the outline of the test plan, test design specifications and the test cases by considering the use cases.

## 1.4 Terminology

| Acronym | Definition |
| --- | --- |
| GUI| Graphical User Interface (GUI) |
| AI| Artificial Intelligent|
| PP| Peace Phase |
| WP| War Phase |
| STR| Strength |
| DEX| Dexterity |
| INT| Intelligence |
| WIS| Wisdom |
| CON| Constitution|
| CHA| Charisma |
| AB| AI Behaviour(s) |



# 2. FEATURES TO BE TESTED 
## 2.1 Graphical User Interface (GUI) 
The game has two main GUI sections: Menu GUI and In-Game GUI. Both sections contain components that need to be tested under their corresponding functions.

## 2.2 Peace Phase (PP) 
PP is chosen as the starting phase, allowing an optional tutorial. This phase includes town management, attribute allocation, NPC interaction, and inventory management.

## 2.3 War Phase (WP) 
WP follows the Peace Phase and includes an optional tutorial. This phase involves gathering, coliseum battles, combat, and inventory management.

## 2.4 AI Behaviors (AB) 
AI should behave as realistically as possible. AI behaviors will be tested under this condition by analyzing AI’s decision-making.

# 3. ITEM PASS/FAIL CRITERIA 
## 3.1 Exit Criteria 
* 100% of the test cases are executed.
* 95% of the test cases passed.
* All High Priority test cases passed.
* At least 80% of the Medium Priority test cases passed.

# 4. REFERENCES 
* [Add references here]

# 5. TEST DESIGN SPECIFICATIONS

## 5.1 Graphical User Interface (GUI)

### 5.1.1 Subfeatures to be tested

#### 5.1.1.1 Play Button (GUI.PLY_BTN)
- Player can click the “Play” button in the main menu. Then the game menu will appear with two buttons: “Continue” and “New Game” to select.

#### 5.1.1.2 Setting Button (GUI.STTS_BTN)
- Player can click the “Setting” button in the main menu. Then the settings menu will appear, containing the “Credits” button and the “Sound Adjustment” bar.

#### 5.1.1.3 Credits Button (GUI.CRD_BTN)
- Player can click the “Credits” button in the settings menu. A panel will be displayed showing the project members and advisors.

#### 5.1.1.4 Back Button (GUI.BACK_BTN)
- Player can click the “Back” button that appears in all menus except the main menu. Clicking it will return the player to the previous menu.

#### 5.1.1.5 Sound Adjustment Bar (GUI.SND_ADJ_BAR)
- Player can drag the button on the “Sound Adjustment” bar in the settings menu. This will adjust both music and effect sounds.

#### 5.1.1.6 Graphical Adjustment Button(s) (GUI.GRP_ADJ_BTN)
- Player can click the “Graphics” button(s) in the settings menu. They can choose between “low,” “medium,” or “high” graphics settings.

#### 5.1.1.7 Continue Button (GUI.CNT_BTN)
- Player can click the “Continue” button in the game menu to continue the game from the last save. This button will only be available if there is a saved game.

#### 5.1.1.8 New Game Button (GUI.NW_GM_BTN)
- Player can click the “New Game” button in the game menu to start a new game. The new game menu will then appear, with the option to select character attributes.

#### 5.1.1.9 Name Specification Text Bar (GUI.NM_SPCF_TXT_BAR)
- Player can click the “Name” text bar in the new game menu and enter a string for the character's name.

#### 5.1.1.10 Class Selection Dropdown Menu (GUI.CLS_SLC_DRP_MEN)
- Player can click the “Class” button in the new game menu to select a character class.

#### 5.1.1.11 Race Selection Dropdown Menu (GUI.RC_SLC_DRP_MEN)
- Player can click the “Race” button in the new game menu to select a race for their character.

#### 5.1.1.12 Attribute Point Increase/Reduce Button(s) (GUI.ATT_PT_INC_RDC_BTN)
- Player can click the “+” or “-” buttons next to each attribute in the new game menu to increase or decrease the attribute points allocated.

#### 5.1.1.13 Start Button (GUI.STRT_BTN)
- Player can click the “Start” button in the new game menu to begin the game. This button will only be available after the player has filled in all the required character preferences.

#### 5.1.1.14 Display Health, Stamina and Level Panel (GUI.DSPL_PRPS_PNL)
- A panel displaying the character’s current “Level,” “Health,” and “Stamina” will appear on the left corner of the screen.

#### 5.1.1.15 Inventory Indicator (GUI.INV_INDC)
- An indicator with a bag icon will appear. Clicking on it will open the player’s “Inventory” menu.

#### 5.1.1.16 Drop Item Button (GUI.DRP_ITM_BTN)
- Player can click the “Drop” button next to an item in the inventory, which will remove the item and destroy it.

#### 5.1.1.17 Building Interaction Button (GUI.BLD_INTR_BTN)
- Player can click the “Interaction” button next to a building. This will open a building-specific interaction panel.

#### 5.1.1.18 Build Button (GUI.BLD_BTN)
- Player can click the “Build” button on a building interaction panel to begin construction.

#### 5.1.1.19 Upgrade Button (GUI.UPGRD_BTN)
- Player can click the “Upgrade” button on a building interaction panel to upgrade the building.

#### 5.1.1.20 Blacksmith Panel (GUI.BLSM_PNL)
- A panel will display with “Craft Item” buttons under the corresponding item slots. Each button will show the cost of crafting each item.

#### 5.1.1.21 Craft Item Button (GUI.CRFT_ITM_BTN)
- Player can click the “Craft Item” button of an item slot. Each button will only be interactable if the player has the required materials.

#### 5.1.1.22 Market Panel (GUI.MRKT_PNL)
- A market panel will be displayed, containing the “Sell Item” and “Buy Item” buttons for each item, along with their costs.

#### 5.1.1.23 Sell Item Button (GUI.SLL_ITM_BTN)
- Player can click the “Sell Item” button next to an item. The item will be removed from the inventory and the player’s stock will be increased by its material value.

#### 5.1.1.24 Buy Item Button (GUI.BY_ITM_BTN)
- Player can click the “Buy Item” button next to an item. The item will be added to the inventory and its cost will be subtracted from the player’s stock.

#### 5.1.1.25 Display Opponent Information Panel (GUI.DSPL_OPP_INF_PNL)
- A panel containing the current “Health,” “Stamina,” and “Level” of the opponent will be displayed on the upper-right corner of the “War Scene”.


### 5.1.2 Test Cases 
| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.PLY_BTN.01 | 2.1.1        | H        | Click the “Play” button in the main menu. The game menu will appear with “Continue” and “New Game” buttons. |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.STTS_BTN.01 | 2.1.2        | M        | Click the "Setting" button in the main menu. The settings menu appears with "Credits" and "Sound Adjustment" options. |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.CRD_BTN.01 | 2.1.3        | L        | Click the "Credits" button in the settings menu. Project members and advisors are displayed.                |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.CRD_BTN.01 | 2.1.3        | L        | Click the "Credits" button in the settings menu. Project members and advisors are displayed.                |

| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.BACK_BTN.01 | 2.1.4        | H        | Click the "Back" button. Return to the previous menu, except the main menu.                                  |



| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.SND_ADJ_BAR.01 | 2.1.5    | M        | Drag the "Sound Adjustment" bar in the settings menu. Adjusts both music and effect sounds.                |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.GRP_ADJ_BTN.01 | 2.1.6    | M        | Click the "Graphics" button in the settings menu. Options "Low", "Medium", and "High" are displayed.        |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.CNT_BTN.01 | 2.1.7        | H        | Click the "Continue" button in the game menu. Continues the game from the last save. Only active if a save exists. |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.NW_GM_BTN.01 | 2.1.8    | M        | Click the "New Game" button in the game menu. The new game menu with character attribute selection appears.  |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.NM_SPCF_TXT_BAR.01 | 2.1.9 | M        | Click the "Name" text bar in the new game menu and input a string.                                          |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.CLS_SLC_DRP_MEN.01 | 2.1.10 | M        | Click the "Class" button in the new game menu and select a class.                                          |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.RC_SLC_DRP_MEN.01 | 2.1.11 | M        | Click the "Race" button in the new game menu and select a race.                                            |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.ATT_PT_INC_RDC_BTN.01 | 2.1.12 | H        | Click "+" or "-" buttons for attributes in the new game menu. Allocates available attribute points.         |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.STRT_BTN.01 | 2.1.13      | H        | Click the "Start" button in the new game menu. The game starts if all character preferences are filled.     |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.DSPL_PRPS_PNL.01 | 2.1.14 | M        | A panel displays current "Level", "Health", and "Stamina" on the left corner of the screen.                |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.INV_INDC.01 | 2.1.15      | M        | Click the inventory indicator (bag icon). Opens the inventory panel.                                       |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.DRP_ITM_BTN.01 | 2.1.16 | M        | Click the "Drop" button for an item. The item is removed from inventory and destroyed.                      |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.BLD_INTR_BTN.01 | 2.1.17 | M        | Player can click the “Interaction” button of the corresponding building. Then the building specific panel will be displayed. |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.BLD_BTN.01 | 2.1.18      | M        | Click the inventory indicator (bag icon). Opens the inventory panel.                                       |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.UPGRD_BTN.01 | 2.1.19 | M        | Player can click the “Upgrade” button of the corresponding building on the corresponding building panel.     |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.BLSM_PNL.01 | 2.1.20 | H        | A panel that contains the “Craft Item” button(s) under the corresponding item slots and their costs will be displayed on the screen. |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.CRFT_ITM_BTN.01 | 2.1.21 | H        | Player can click the “Craft Item” button of the corresponding item slot. Each button of the item slot will be interactable if and only if the player has sufficient materials. |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.MRKT_PNL.01 | 2.1.22 | H        | A panel that contains the “Sell Item” and “Buy Item” button(s) under the corresponding items and their values/costs will be displayed on the screen. |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.SLL_ITM_BTN.01 | 2.1.23 | H        | Player can click the “Sell Item” button of the corresponding item. Then the item will be removed from the inventory and material value will be added to the stock of the player. |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.BY_ITM_BTN.01 | 2.1.24 | H        | Player can click the “Buy Item” button of the corresponding item. Then the item will be added to the inventory and material cost will be subtracted from the stock of the player. |


| TC ID          | Requirements | Priority | Scenario Description                                                                                       |
| -------------- | ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| GUI.DSPL_OPP_INF_PNL.01 | 2.1.25 | H        | A panel that contains the current “Health”, “Stamina” and level information of the opponent will be displayed on the right upper corner of the “War Scene”. |


## 5.2 Peace Phase (PP)

### 5.2.1 Subfeatures to be tested

#### 5.2.1.1 Town Management (PP.TM)
- The player can build and upgrade buildings and interact with panels such as the Market and Blacksmith.

#### 5.2.1.2 Stat Point Allocation (PP.STP)
- The player can assign stat points to attributes like STR, DEX, and INT, with changes reflected in the character panel.

#### 5.2.1.3 NPC Interaction (PP.NPC)
- The player can interact with NPCs that become available based on town progression and unlocked buildings.

#### 5.2.1.4 Inventory Management (PP.INV)
- The player can open the inventory, drop items, and equip or unequip gear.

#### 5.2.1.5 Tutorial (PP.TUT)
- If enabled, the tutorial panel is shown at the start of Peace Phase and can be skipped or completed by the player.

### 5.2.2 Test Cases



| TC ID      | Requirements | Priority | Scenario Description                                  |
|------------|--------------|----------|--------------------------------------------------------|
| PP.TM.01   | 2.2.1        | H        | The player builds a new building in town.              |
| PP.TM.02   | 2.2.1        | M        | The player upgrades an existing building.              |



| TC ID      | Requirements | Priority | Scenario Description                                  |
|------------|--------------|----------|--------------------------------------------------------|
| PP.STP.01  | 2.2.2        | H        | The player assigns stat points and the character attributes update correctly. |



| TC ID      | Requirements | Priority | Scenario Description                                  |
|------------|--------------|----------|--------------------------------------------------------|
| PP.NPC.01  | 2.2.3        | M        | The player interacts with an NPC after unlocking it through town progression. |



| TC ID      | Requirements | Priority | Scenario Description                                  |
|------------|--------------|----------|--------------------------------------------------------|
| PP.INV.01  | 2.2.4        | H        | The player opens the inventory from the UI.            |
| PP.INV.02  | 2.2.4        | M        | The player drops an item and it is removed from the inventory. |
| PP.INV.03  | 2.2.4        | M        | The player equips and unequips an item correctly.       |


| TC ID      | Requirements | Priority | Scenario Description                                  |
|------------|--------------|----------|--------------------------------------------------------|
| PP.TUT.01  | 2.2.5        | H        | The tutorial appears when a new game starts with tutorial enabled. |
| PP.TUT.02  | 2.2.5        | L        | The player skips the tutorial and enters the game.     |
| PP.TUT.03  | 2.2.5        | L        | The player completes all tutorial steps and continues to the Peace Phase. |


## 5.3 War Phase (WP)

### 5.3.1 Subfeatures to be tested

#### 5.3.1.1 Gathering (WP.G)
- The player directs the process of collecting resource materials by rolling dice and determines whether an encounter will occur.

#### 5.3.1.2 Opponent Founded (WP.OF)
- The player determines whether an encounter has occurred during resource gathering and considers the option to fight or flee.

#### 5.3.1.3 Going to the Colosseum (WP.GC)
- The player goes to the Colosseum to join the tournament and progress through the stages.

#### 5.3.1.4 Starting Combat (WP.SC)
- When the combat starts, the player enters the fight by taking attacking or defending actions in accordance with the combat mechanics.

#### 5.3.1.5 Rolling the Dice (WP.RD)
- The player rolls dice to determine the process of gathering materials, enemy encounters, battle success rates (attack, defense, escape), and enemy types.

#### 5.3.1.6 Attacking with the Current Weapon (WP.ACW)
- The player attacks the opponent using his/her current weapon and the damage dealt to the opponent is calculated correctly.

#### 5.3.1.7 Attack with a Spell (WP.AS)
- The player attacks using spell mana and the spells' effects work correctly.

#### 5.3.1.8 Movement (WP.M)
- The player moves right or left in the combat area to position strategically.

#### 5.3.1.9 Defending (WP.D)
- The player takes defensive actions to reduce incoming damage and calculations are processed correctly.

#### 5.3.1.10 Ending the Turn (WP.ET)
- When the player runs out of available action points or manually ends his/her round, the transition to the next round occurs smoothly.

#### 5.3.1.11 Finish Phase (WP.FP)
- The player can complete the battle phase, advance to the next phase in the Colosseum, or return to the city with the collected resources.


### 5.3.2 Test Cases



| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|---------------------------------------------------------------------------------------|
| WP.G.01  | 2.3.1        | H        | The player collects resources by rolling the dice and gets the correct amount of resources. |
| WP.G.02  | 2.3.1        | H        | The player collects resources by rolling dice and encounters an enemy.                |
| WP.G.03  | 2.3.1        | M        | The player rolls the dice but fails to collect resources and does not receive any resources. |
| WP.G.04  | 2.3.1        | H        | The player rolls dice, collects resources, and encounters enemies, but an error occurs during resource collection. |



| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|---------------------------------------------------------------------------------------|
| WP.OF.01 | 2.3.2        | H        | The player encounters an enemy and chooses to either fight or flee.                    |
| WP.OF.02 | 2.3.2        | H        | The player encounters an enemy and chooses to fight, combat options become active.    |
| WP.OF.03 | 2.3.2        | H        | If the player encounters an enemy and chooses the escape option, the player can successfully escape. |



| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|---------------------------------------------------------------------------------------|
| WP.GC.01 | 2.3.3        | H        | The player goes to the arena and selects the appropriate tournament stage to participate in. |
| WP.GC.02 | 2.3.3        | H        | The player selects the appropriate tier in the arena to participate in the tournament, but has not reached the sufficient tier to participate in the tournament. |



| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|---------------------------------------------------------------------------------------|
| WP.SC.01 | 2.3.4        | H        | The player begins the battle and can perform the actions of attacking, defending, or moving. |
| WP.SC.02 | 2.3.4        | H        | Accurate Reflection of Resources and the Situation of Shortage of Resources when War Begins. |



| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|---------------------------------------------------------------------------------------|
| WP.RD.01 | 2.3.5        | M        | The player rolls the dice and depending on the result, the resource collection process is affected accordingly. |
| WP.RD.02 | 2.3.5        | M        | The player rolls the dice and the result triggers a combat encounter, affecting attack/defense rates. |
| WP.RD.03 | 2.3.5        | M        | The player rolls the dice, but encounters an unexpected situation and the resource collection process is interrupted. |



| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|---------------------------------------------------------------------------------------|
| WP.ACW.01| 2.3.6        | H        | The player attacks using their current weapon and the damage calculation is done correctly. |
| WP.ACW.02| 2.3.6        | H        | The player attacks an enemy and the damage taken is reduced due to the enemy's armor. Armor is an accurate calculation of how much the player will reduce the damage from their attack. |



| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|---------------------------------------------------------------------------------------|
| WP.ACS.01| 2.3.7        | M        | The player attacks using magic, and mana and magic effects are calculated correctly.    |
| WP.ACS.02| 2.3.7        | M        | The player casts a spell, but the spell cast fails due to insufficient mana.           |
| WP.ACS.03| 2.3.7        | M        | The player tries to use magic but the magic attack fails.                             |



| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|---------------------------------------------------------------------------------------|
| WP.M.01  | 2.3.8        | H        | The player moves left or right on the battlefield and takes strategic positions.      |
| WP.M.02  | 2.3.8        | H        | The player wants to move but is stuck with movement restrictions.                     |



| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|---------------------------------------------------------------------------------------|
| WP.D.01  | 2.3.9        | H        | The player reduces damage by blocking incoming attacks and the calculations are made correctly, but is stuck with movement restrictions. |
| WP.D.02  | 2.3.9        | H        | The player defends but the damage reduction calculation is incorrect.                |


| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|---------------------------------------------------------------------------------------|
| WP.ET.01 | 2.3.10       | H        | The player ends the round manually and moves on to the next stage without any problems. |
| WP.ET.02 | 2.3.10       | H        | The player wants to end the round, but the phase transition system is faulty and cannot continue. |



| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|---------------------------------------------------------------------------------------|
| WP.FP.01 | 2.3.11       | H        | The player completes the battle phase. The player returns to the city with the resources he collected without any problems. |
| WP.FP.02 | 2.3.11       | H        | The player completes the battle phase, checks the inventory in the city and correctly stores the resources the player has collected. |


## 5.4 AI Behaviours (AB)

### 5.4.1 Subfeatures to be tested

#### 5.4.1.1 Accessing PP and WP Functions (AB.AC)
-The AI needs to properly access and use both PP and WP functions to make decisions based on the current context.

#### 5.4.1.2 Making Reasonable Decisions (AB.MRD)
-AI needs to make logical decisions based on past, present, and future conditions.

##### 5.4.1.2.1 Considering Past (AB.MRD.CP)
-The AI evaluates past combat history and player characteristics, making decisions that align with past patterns or weaknesses.

##### 5.4.1.2.2 Analyzing Present (AB.MRD.AP)
-Artificial intelligence analyzes both the warriors' characteristics (health, attack, defense) and their equipment in order to make the best decisions during battle.

##### 5.4.1.2.3 Calculating Future (AB.MRD.CF)
-AI predicts the consequences of actions in the near future to maximize the chances of success.

#### 5.4.1.3 Making Mistake (AB.MM)
-The AI sometimes makes mistakes or bad decisions, which makes combat feel more human.

### 5.4.2 Test Cases



| TC ID    | Requirements | Priority | Scenario Description                                                                  |
|----------|--------------|----------|----------------------------------------------------------------------------------------|
| AB.AC.01 | 2.4.1        | H        | The AI correctly accesses the PP and WP functions required to initiate a combat phase. |



| TC ID       | Requirements | Priority | Scenario Description                                                                   |
|-------------|--------------|----------|-----------------------------------------------------------------------------------------|
| AB.MRD.CP.01| 2.4.2.1      | M        | The AI is successful in determining its strategy by taking into account the player's combat history. |



| TC ID       | Requirements | Priority | Scenario Description                                                                   |
|-------------|--------------|----------|-----------------------------------------------------------------------------------------|
| AB.MRD.AP.01| 2.4.2.2      | H        | AI accurately analyzes the current situation, taking into account the statistics of both the player and the opponent. |
| AB.MRD.AP.02| 2.4.2.2      | H        | The AI underestimates the player's equipment, leading to poor decisions.                |



| TC ID       | Requirements | Priority | Scenario Description                                                                   |
|-------------|--------------|----------|-----------------------------------------------------------------------------------------|
| AB.MRD.CF.01| 2.4.2.3      | L        | AI successfully predicts the future consequences of its actions.                        |



| TC ID       | Requirements | Priority | Scenario Description                                                                   |
|-------------|--------------|----------|-----------------------------------------------------------------------------------------|
| AB.MM.01    | 2.4.3        | M        | The AI makes an unexpected mistake during combat, for example using an attack that is inappropriate for the situation. |
| AB.MM.02    | 2.4.3        | M        | AI makes human-like mistakes, such as misjudging enemy capabilities.                    |


# 6 Detailed Test Cases
## 6.1 GUI.S_STRT_BTN.01

| **TC ID**                        | GUI.PLY_BTN.01                                                  |
|-----------------------------------|-----------------------------------------------------------------|
| **Purpose**                       | Opens the game menu from the main menu.                         |
| **Requirements**                  | 2.1.1                                                           |
| **Priority**                      | High                                                            |
| **Estimated Time Needed**         | 1 Minute                                                        |
| **Dependency**                    | Main menu is displayed.                                         |
| **Setup**                         | Game is launched, and the main menu is visible.                 |
| **Procedure**                     | [A01] Click the "Play" button in the main menu.                 |
|                                   | [V01] The game menu appears with "Continue" and "New Game" buttons. |
| **Cleanup**                       | Return to the main menu.                                        |

