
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
{| class="wikitable"
|+ GUI Components
|-
! Feature !! Description
|-
| GUI.PLY_BTN || Play Button: Displays game menu.
|-
| GUI.STTS_BTN || Settings Button: Displays settings menu.
|-
| GUI.CRD_BTN || Credits Button: Displays project members.
|-
| GUI.BACK_BTN || Back Button: Returns to the previous menu.
|-
| GUI.SND_ADJ_BAR || Sound Adjustment Bar: Adjusts music and effect sounds.
|-
| GUI.GRP_ADJ_BTN || Graphics Button: Select low, medium, or high graphics.
|-
| GUI.CNT_BTN || Continue Button: Resumes last save.
|-
| GUI.NW_GM_BTN || New Game Button: Opens new game menu.
|-
| GUI.NM_SPCF_TXT_BAR || Name Input Bar: Allows name input.
|-
| GUI.CLS_SLC_DRP_MEN || Class Dropdown: Allows class selection.
|-
| GUI.RC_SLC_DRP_MEN || Race Dropdown: Allows race selection.
|-
| GUI.ATT_PT_INC_RDC_BTN || Attribute Buttons: Allocates attribute points.
|-
| GUI.STRT_BTN || Start Button: Begins game if character is fully set.
|}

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
