<p align="center">
  <h1>ÇANKAYA UNIVERSITY</h1>
  <h2>FACULTY OF ENGINEERING</h2>
  <h3>COMPUTER ENGINEERING DEPARTMENT</h3>
</p>
== Test Plan, Test Design Specifications and Test Cases ==
'''Version 1'''

=== CENG 408 ===
''Innovative System Design and Development II''

'''Rule and Munus: AI Based Game Development Project'''

'''Team Members:'''
* Dorukhan YILDIZ - 202011003
* Sezer Can EKİZ - 202011034
* Ömer YURTALAN - 202011050
* Semih OĞUZ – 201911033

'''Advisors:'''
* Doç. Dr. Gül TOKDEMİR
* Dr. Öğr. Üyesi Talha KARADENİZ
* Arş. Gör. Sezer UĞUZ

== 1. INTRODUCTION ==
=== 1.1 Version Control ===
{| class="wikitable"
|+ Version History
|-
! Version No !! Description of Changes !! Date
|-
| 1.0 || First Version || March 28, 2025
|}

=== 1.2 Overview ===
This document is a guideline to the users that are chosen as testers and developers of the project itself.

=== 1.3 Scope ===
The scope of the document is determining the outline of the test plan, test design specifications and the test cases by considering the use cases.

=== 1.4 Terminology ===
{| class="wikitable"
|+ Acronyms and Definitions
|-
! Acronym !! Definition
|-
| GUI || Graphical User Interface
|-
| AI || Artificial Intelligence
|-
| PP || Peace Phase
|-
| WP || War Phase
|-
| STR || Strength
|-
| DEX || Dexterity
|-
| INT || Intelligence
|-
| WIS || Wisdom
|-
| CON || Constitution
|-
| CHA || Charisma
|-
| AB || AI Behaviour(s)
|}

== 2. FEATURES TO BE TESTED ==
=== 2.1 Graphical User Interface (GUI) ===
The game has two main GUI sections: Menu GUI and In-Game GUI. Both sections contain components that need to be tested under their corresponding functions.

=== 2.2 Peace Phase (PP) ===
PP is chosen as the starting phase, allowing an optional tutorial. This phase includes town management, attribute allocation, NPC interaction, and inventory management.

=== 2.3 War Phase (WP) ===
WP follows the Peace Phase and includes an optional tutorial. This phase involves gathering, coliseum battles, combat, and inventory management.

=== 2.4 AI Behaviors (AB) ===
AI should behave as realistically as possible. AI behaviors will be tested under this condition by analyzing AI’s decision-making.

== 3. ITEM PASS/FAIL CRITERIA ==
=== 3.1 Exit Criteria ===
* 100% of the test cases are executed.
* 95% of the test cases passed.
* All High Priority test cases passed.
* At least 80% of the Medium Priority test cases passed.

== 4. REFERENCES ==
* [Add references here]

== 5. TEST DESIGN SPECIFICATIONS ==
=== 5.1 Graphical User Interface (GUI) ===
==== 5.1.1 Subfeatures to be tested ====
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

==== 5.1.2 Test Cases ====
{| class="wikitable"
|+ GUI Test Cases
|-
! TC ID !! Requirements !! Priority !! Scenario Description
|-
| GUI.PLY_BTN.01 || 2.1.1 || H || Click "Play" button in the main menu, the game menu appears.
|-
| GUI.STTS_BTN.01 || 2.1.2 || M || Click "Settings" button, the settings menu appears.
|-
| GUI.CRD_BTN.01 || 2.1.3 || L || Click "Credits" button, project members are displayed.
|-
| GUI.BACK_BTN.01 || 2.1.4 || H || Click "Back" button, returns to the previous menu.
|-
| GUI.SND_ADJ_BAR.01 || 2.1.5 || M || Adjust "Sound Adjustment" bar, modifies sound levels.
|-
| GUI.GRP_ADJ_BTN.01 || 2.1.6 || M || Click "Graphics" button, options are displayed.
|-
| GUI.CNT_BTN.01 || 2.1.7 || H || Click "Continue" button, resumes saved game.
|-
| GUI.NW_GM_BTN.01 || 2.1.8 || M || Click "New Game" button, new game menu appears.
|-
| GUI.NM_SPCF_TXT_BAR.01 || 2.1.9 || M || Click name input bar, enter text.
|-
| GUI.CLS_SLC_DRP_MEN.01 || 2.1.10 || M || Click "Class" button, select a class.
|-
| GUI.RC_SLC_DRP_MEN.01 || 2.1.11 || M || Click "Race" button, select a race.
|-
| GUI.ATT_PT_INC_RDC_BTN.01 || 2.1.12 || H || Click "+" or "-" buttons, adjusts attributes.
|-
| GUI.STRT_BTN.01 || 2.1.13 || H || Click "Start" button, game begins.
|}




