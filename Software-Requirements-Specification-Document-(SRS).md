# Rule and Munus Software Requirements Specification Document

# 1. Introduction
## 1.1 Purpose of This Document
The purpose of this document is to show the functional requirements and non-functional requirements of our game called Rule and Munus. In addition, this document is a guide prepared to show the goals, mechanics and technical features of our game. The main purpose of the document is to provide a roadmap during the development phase to ensure that all functions are compatible with design and user expectations.
## 1.2 Problem Definition
In modern games, difficult situations may arise when seamlessly combining elements such as combat, resource management, strategy and artificial intelligence integration. This limits the replayability of the game for players. It can also lead to predictable experiences. Rule and Munus aims to eliminate this problem by offering dynamic turn-based combat and an artificial intelligence that constantly improves itself with the player. The game features unique dice-based mechanics and the integration of features inspired by well-known games, creating an impressive and unpredictable game. The main problem we are trying to solve with this game is the lack of an artificial intelligence that reflects player actions and changes in complex situations and adapts to the conditions it finds itself in. It aims to provide interesting experiences to the player by providing competitive and balanced combat.
## 1.3 Scope of This Project
Rule and Munus is a single-player, turn-based strategy game that combines the tactical RPG and roguelike genres. The game, set in an isometric world created with rich details, consists of two main stages:
1. **Peace Phase:** Peace Phase: Players manage a town; builds, upgrades buildings, crafts/sells/buys items, and improves your characters with stat distribution.
1. **War Phase:** Players roll dice when they want to gather supplies, fight, or participate in gladiatorial tournaments. Combat is strategic, turn-based, and dice rolls can influence battle strategies

The highlight of the game is the dynamic AI opponent, the King of Gladiators, who plays the game with the player, improving himself over time and serving as the main opponent. Project limits include:
* **Platform:** PC
* **Language:** C#
* **Graphics:** 2D isometric view
* **Target audience:** Those who love tactical RPG and turn-based strategy games

By combining components such as resource management, dice mechanics and adaptive artificial intelligence, this project aims to challenge players' strategic skills. The other goal is to provide a unique and replayable experience.

## 1.4 Glossary
| Term | Description |
| --- | --- |
| AI (Artificial Intelligence) | AI (Artificial Intelligence) refers to a computer system created to make decisions akin to a human being. In this game, an AI governs the King of Gladiators, emulating human thought processes and adapting to the player's moves. |
| Action Points (AP) | Action Points (AP) serve as a resource for players or AI to execute various actions in combat, including attacking, defending, or utilizing abilities. |
| Colosseum | Colosseum A mode in which players take part in gladiator tournaments, confronting adversaries in orchestrated fights to progress the narrative and gain rewards.|
| Combat Interface | Combat Interface A strategic grid framework that allows players to engage in turn-based combat against their opponents. |
| Dice Mechanics | Dice Mechanics refer to a system in which the results of dice rolls influence the success of various actions, the caliber of crafted items, and the results of events. For instance, a d20 may be used for gathering materials, while a d100 is utilized to assess the quality of item crafting. |
| Encounter | Encounter A chance occurrence during the War Phase, in which the player either confronts an adversary or collects resources determined by the results of a dice roll. |
| Heuristic-based Decision-making | Heuristic-based Decision-making A strategy employed by the game’s AI to reach decisions through straightforward rules instead of intricate computations, ensuring a balance between efficiency and flexibility. |
| Isometric View | Heuristic-based Decision-making A strategy employed by the game’s AI to reach decisions through straightforward rules instead of intricate computations, ensuring a balance between efficiency and flexibility. |
| Peace Phase | The Peace Phase is the game section focused on managing the city, creating characters, and improving these created characters. |
| Roguelike | A sub-genre of games characterized by procedurally generated challenges, randomness, and a high degree of replayability. |
| Stat Points | Roguelike refers to a sub-category of games known for their procedurally generated challenges, an element of randomness, and significant replay value. |
| Turn-based Combat | Turn-Based Combat is when players and opponents take turns performing actions. Resources such as action points are used. The Battle Phase is the part of the game where players collect supplies, participate in fights, or take part in the Coliseum. |
| War Phase | The gameplay phase where players gather materials, engage in combat, or participate in the Colosseum. |
| Unity Engine | Unity Engine is a game development platform used in game production and handles graphics rendering, physics and AI behavior. |
| User Interface (UI) | User Interface (UI) is the visual and interactive elements that allow players to perform actions, organize inventory, and navigate game menus. |
| XP (Experience Points) | XP are points that players earn through activities such as combat and crafting, which help them level up their characters |

## 1.5 References
[Figure 3](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww2.stardust-testing.com%2Fen%2Ftesting-in-the-agile-model&psig=AOvVaw1OCA8_mKN-hOmLARDP4iax&ust=1733564532673000&source=images&cd=vfe&opi=89978449&ved=0CBQQjRxqFwoTCIiXsaftkooDFQAAAAAdAAAAABBW)


## 1.6 Overview
This archive is organized to supply a clear understanding of the amusement, client profiles, framework necessities, utilitarian highlights, client interface plans, and UML models. Begins with an clarification and proceeds with the outline, framework necessities, UI plans and utilize case portrayals.

# 2. Overall Description
## 2.1 Product Perspective
This archive is organized to supply a clear understanding of the amusement, client profiles, framework necessities, utilitarian highlights, client interface plans, and UML models. Begins with an clarification and proceeds with the outline, framework necessities, UI plans and utilize case portrayals.
* **Standalone Operation:** The game itself is autonomous and does not depend on other systems or services. A player interacts with the game via an intuitive interface on a PC; it also does not depend on third-party platforms for gameplay.
* **Relation to Existing Systems:**
	* Inspired by Swords and Sandals, this game adds new strategic skin to city building and AI-powered opponent interactions. It also preserves the basic combat mechanics.
	* Borrowing from Dungeons and Dragons added depth to gameplay by inspiring the use of dice-based mechanics to provide randomness and decision-making. 
	* The turn-based structure of Sid Meier's Civilization VI has been adapted in order to merge strategic peace and war phases.
	* It borrows town development and crafting mechanics from Loop Hero, adapted to offer bespoke player development. 
* **Innovative Features:** It features a unique, realistically human-like AI opponent known as the King of the Gladiators, dynamic in nature and changing upon the player's every action. This AI is reflective of the player's strategy, of growing strength, and is designed for persistence throughout the game to offer unique, adaptive gameplay.
* **Gameplay Integration:** The game goes a long way to making resource management, character progression, and turn-based combat a well-balanced and engaging experience. Players will switch between Peace and War Phases, making strategic decisions that directly influence their progress and success. From this point of view, Rule and Munus are an innovative project in the genres of turn-based strategy and tactical RPG; they introduce new aspects to existing systems and patch gaps in adaptive AI and replayability.

### 2.1.1 Hardware Interfaces
Users can play the game with a general PC device that runs a compatible operating system. Necessary hardware requirements are. 
1. **Game Console:** User can interact with the system by corresponding buttons of Game Console to take actions.
1. **Keyboard:** User can interact with the system by corresponding keys such as selecting an action from the action bar in combat by numbers.
1. **Mouse:** Mouse can do user interactions like clicking on an action on action bar or clicking on any building to display respective set of actions

### 2.1.2 Software Interfaces
**Asset Management:**
* It states about the handling mechanism that would be applied on to all game textures, sounds and models. The process is provided using the calls made on OS which facilitates game interaction with FS for dynamically loading or saving different sets of assets throughout the course of runtime,
**Unity Requirement:**
* Unity is highly needed for the construction and implementation of the functional needs of the game. This will provide a complete set of tools and structure for building the features of the gameplay, UI elements, and the overall mechanics of the game.

* **Windows and macOS Compatibility:**
	* The game of Rule and Munus is compatible with Windows and macOS computers. This makes the game accessible for a wide number of players using these operating systems.
* **Physics Computations:**
	* Calculations such as gravity, collision and application of forces will be carried out through the Unity3D game engine. This will enable more realistic interactions to be implemented in the game world.
* **Object Collisions and Interactions:**
	* This would be handled by Unity3D. For example, when collisions occur between characters or objects, the physics in Unity will compute the result of the collision, and the interactions would be smooth.
* **Animations:**
	* Unity3D has to deal with character and object animations, thus enabling transitions, movements, and multiple other visual effects. Character walking, jumping, or any object-specific animations like rotation or glow.

### 2.1.3 User Interfaces
Key interface components include:
* **Main Menu:** This shall contain the buttons of play, settings, and credits.
* **Town Interface:** An isometric elaborated view of the town. The players will have the option of clicking on the buildings to build, upgrade, and engage the right NPC accordingly.
* Character Menu: character stats, inventory, equipped items
* **Combat Interface:** turn-based tactical grid system with action points, dice roll results, combat options: attack, defend, use skill, flee.
* **War Phase Interface:** allow user to choose either gather or go to coliseum. This interface is designed to be used both with mouse-and-keyboard or game console inputs. Users can easily navigate around and control with ease.
## 2.2 Product Functions
Key Features and Functions of Rule and Munus:
1. **Peace Phase:**
	* Town-building and upgrading.
	* Craft items with gathered materials.
	* Sell and buy items in the market.
	* Assign stat points for character development.
1. **War Phase:**
	* Gather materials by rolling dice and events in turns.
	* Combat will give options to attack, run, use skill, and defend
	* Take part in the gladiator tournaments for rewards and story progress.
1. **Human-like AI:**
	* Dynamic evolution shared with the player's actions.
	* The main opponent-the King of Gladiators-controlled by AI, strategically modifies himself and grows stronger with time.
1. **Dynamic Gameplay Elements:**
	* Randomized events and loot via dice rolls.
	* Strategic decision-making influences story progression and AI behavior.

## 2.3 User Characteristics
* **Primary Audience:**
	* Gamers interested in turn-based strategy, tactical RPGs, and rouge-like games.
* **Goals:**
	* To experience strategic decision-making in improving character and combat actions.
	* To challenge a dynamic AI opponent.
	* To progress through a basic story while improving their character.
* **Skills:**
	* Basic familiarity with PC gaming controls (keyboard and mouse or game console).

## 2.4 Assumptions and Dependencies
* **Assumptions:**
	* Players will be equipped with PCs that meet at least the minimum hardware requirements.
	* No external server or online connection is required for core gameplay.
* **Dependencies:**
	* Development relies on the Unity Engine and C# programming language for implementation.
	* Graphics and UI assets rely on third-party design tools such as Adobe Photoshop or Blender.
	* AI components rely on machine learning frameworks integrated into Unity.

# 3. Specific Requirements
## 3.1 External Interface Requirements
**Input:**
* Player input via mouse and keyboard to select actions, manage inventory, and interact with in-game menus.
* Dice rolling mechanism triggered by player input; the result of the roll is displayed on screen. Output:
**Output:**
* Isometric representation of town, character and battle.
* Step-by-step representation of dice rolls, actions taken, and AI decisions.
* Notification system for resource gain/loss, loot and battle results. 
**Behavior:**
* Smooth transitions between Peace and War Phases based on player actions.
* Artificial intelligence will dynamically adapt to players' strategies in battle and city development.
* Player decisions are kept clear and consistently fed back.

## 3.2 Functional Requirements
### 3.2.1 Peace and War Phase
The flow of the game is divided into the Peace and War Phases, each with a different way of gameplay. During the Peace Phase, the player will manage the town, arrange his inventory, review the materials, and build new constructions. For instance, the Blacksmith allows for the creation of items, and generally, at each leveling up, stat points can be spent on improving one's character attributes. This War Phase is action-packed; players can gather material, fight, or take part in the gladiator tournament. In these phases, the transition from one phase to the next maintains a balance between a strategic preparatory phase and an active gameplay phase. It lets players fine-tune their strategy in the Peace Phase, followed by taking to the actual War Phase.
### 3.2.2 Town Management
The player builds and upgrades various buildings throughout the game. Simple buildings like the Market are first constructed, enabling the player to trade and perform simple upkeep. While upgrading buildings, new features are gradually made available. The Blacksmith and Wizard buildings can be upgraded for a higher-tier item craft to have more rare or powerful gear, for instance. Similarly, with the upgrading of buildings, gathering materials becomes much better and diverse in their type, so actions can also be performed accordingly to make better, strong progress in the game. This, therefore, means that with each building upgraded, qualities of items and resources become available to the players for even better benefits in their quest.
### 3.2.3 NPC Interactions
Through the process of building and upgrading buildings in their town, the player unlocks the ability to interact with NPCs to trade and craft items. The market already exists and enables the trade of basic items and materials from the very beginning. As the town develops and buildings are upgraded, new NPCs appear that sell more valuable and powerful items. In this way, the player can collect resources from these interactions. Similarly, crafting NPCs like the Blacksmith allows players to create new items using the materials they collect.. The manufacturing of items starts with rather simple ones, but, as with the rest of the game content, upgrading town buildings unlocks the possibility to craft more advanced and powerful items. Quality depends on a d100 roll, which increases the possibility of getting rare and powerful items. NPCs guide players on crafting recipes and required materials. Building and upgrading the structures gives power to players to take a stronger management role in the town, where interacting with the NPCs enables trade, crafting, and making strategic decisions-a process where players get an opportunity to strengthen themselves and generate resources.
### 3.2.4 Character Attribute Points
Character attributes have a direct relation to success and performance in combat, among other aspects of the game. Strength amplifies the damage dealt with equipped items and is crucial for all actions requiring physical power. Intelligence amplifies the character's maximum mana and enhances spell effectiveness, therefore making the abilities of magic much stronger. Constitution increases the character's health points, which help in survival. Dexterity reduces the amount of damage taken while on defense and also increases mobility, thus making a character more agile. Charisma is very important in trading, as it allows the player to buy items at a lower price and sell them for more value. These attributes can be distributed strategically to fit different playstyles and provide advantages in various challenges throughout the game.
### 3.2.5 AI Behaviours
AI behaviors are shaped by the game structure and the player's interactions. The AI adapts to the player's chosen role and the progression of the game. It analyzes the player's movements and preferences to devise strategies. In combat, the AI analyzes the player's defense tactics and creates counter-attack plans. Also, the action and decisions taken by AI vary with different stages of the game. That too requires it to adapt to peaceful and combat situations. The AI reacts to the player's role and further polishes those reactions continuously with the dynamics of the game. This makes the game dynamic in experience because the player keeps facing new challenges throughout the game.
### 3.2.6 Gathering and Loot
The Gathering phase generates the type and quantity of the enemies the player will face through a dice system. This impacts the level of challenge and the variations of enemies encountered. After the combat is over, the player goes through the Loot system to gain loot. The type and quantity of loot depends on the outcome of the fight and is awarded to the player by adding it to their inventory.
### 3.2.7 Roll a Dice
Gathering and looting are done with the help of a dice mechanism. The dice rolls determine the amount and type of enemies, or the percentage chance of successful attack or defense if combat takes place. That makes the game more dynamic, not turning into a routine or some sort of drill for players.
### 3.2.8 Combat Mechanics
If the player uses turn-based combat, the game loads a battle scene. In the battle scene, the player has a few options: to attack with an equipped weapon, to use scrolls or mana for powerful skills, to move left or right for repositioning, to wait and see what the enemy does next, or to defend and reduce the damage taken. These various combat options offer a bunch of strategic possibilities to players, enabling them to adapt to every situation and the behavior of their enemy.
### 3.2.9 Go to Coliseum
Three of the options that the player can choose from in the Colosseum are as follows: Encounter, Gladiator or King.Based on his selection, he enters the arena and can fight at a certain level of difficulty. Each of these options presents a different type of challenge and hence compels the player to decide strategically.

## 3.4 Performance Requirements
The following performance indicators will be focused on to ensure that the player's experience is smooth and entertaining:
1. **Response Time:**
 * User Input to Action Execution: Less than 100 milliseconds for town management actions, inventory management, and combat commands.
 * Dice Roll Feedback: Results to be displayed within 1 second from when the roll was triggered.
 * Phase Transitions: Peace-to-War or War-to-Peace transitions should be completed in less than 2 seconds.
1. **Throughput:**
 * Up to 100 active AI decision processes per second to simulate the King of the Gladiators' human-like behavior.
1. Scalability:
 * The game should run consistently at a set framerate on both minimum and recommended hardware specifications.
 * Towns with up to 10 buildings, inventories holding 100 items, and combat involving up to 2 opponents simultaneously should function without framerate drops below 60 FPS on recommended specifications and 30 FPS on minimum specifications.
The minimum and recommended hardware specifications are as follows:
 * **Minimum Requirements:**
	* Processor: Dual-core CPU (2.0 GHz or faster)
	* RAM: 4 GB
	* Graphics Card: Integrated GPU supporting DirectX 10 or OpenGL 3.3
	* Storage: 2 GB free space
	* Operating System: Windows 10 or newer

These specifications are selected to balance performance and accessibility, ensuring smooth gameplay and high-quality visuals for most players.

## 3.5 Design Constraints
1. **Regulatory Compliance:**
	* The game will have to follow all copyright laws and licensing agreements, especially in inspirations taken from other games and systems.
	* The game has to respect the data protection policy, which means any save-game files or user profiles should be saved securely and locally.
1. **Environmental Constraints:**
	* The game shall be strictly designed for PC-based platforms only and shall not work on mobile devices or consoles.
	* The game is supposed to work offline and not depend on any form of internet connectivity.
1. **Technical Limitations:**
	* The AI system relies on heuristic-based decision-making rather than advanced neural networks to reduce computational complexity and meet performance requirements on minimum hardware.
	* Graphics are limited to 2D isometric rendering to ensure compatibility with lower-end systems while maintaining visual clarity and style.
	* The dice mechanics and their associated randomization functions must be lightweight, deterministic, and optimized for fast execution without impacting other game systems.
1. **Development Constraints:**
	* The game is developed in C# using the Unity Engine, restricting certain features to those supported by the engine.
	* A fixed development timeline requires prioritization of core gameplay mechanics over extended features such as multiplayer or extensive cutscenes.
# 3.6 Software System Attributes
### 3.6.1 Reliability
* The system shall handle all the expected inputs and it shall response w/o crash. In case of any failure, the mean time to repair shall be between 1 to 24 hours.
* Save and load shall be robust - no data corruption in normal use.
* Core gameplay mechanics (including but not limited to combat, crafting, AI behavior) shall function correctly in all the defined scenarios with appropriate error handling for invalid input or states.
### 3.6.2 Availability
* The game should be playable in offline mode and not depend on any network.
* It should be ready to play directly after installing the build, not depending on services or updates
### 3.6.3 Security
* Debug utilities/administrative functionality shall be unavailable to non-developers in a production build
### 3.6.4 Maintainability
* Code will be modular with clear boundaries separating game logic from AI routines and also from UI.
* Each major system will have accompanying documentation to help when updating or fixing bugs.
* Error logs will be produced upon crashes or strange behavior to ease debugging.
### 3.6.5 Portability
* The game is being developed on the Windows operating system. Due to using the Unity Engine and C#, this allows compatibility with macOS or Linux should additional platforms be desired in the future.
* System configurations include resolutions and graphical settings that can be changed for different hardware capabilities
### 3.6.6 Usability
* User interface shall guide players through complex game mechanics like crafting, combat, and town management.
* Tutorials will introduce core functionality and dice mechanics in step-by-step parts to ease into the learning curve.
* Visual and audio confirmation of player interactions shall be communicated clearly for a variety of situations that occur in a game, such as rolling dice, combat outcomes, and crafting completion.
### 3.6.7 Scalability
* The game will be able to support expansions-such as additional skills, AI behaviors, or new item sets-without heavy reworking of the core systems.
* AI computation scales proportionally with player actions to maintain consistent challenge without affecting performance.
________________________________________
## 3.7 Safety Requirements
Rule and Munus does not involve any form of real-world physical threat but does need to address safety-critical software aspects in order to protect the user's experience:
* **Data Safety:**
	* Backup mechanisms will be in place to ensure that save files are not corrupted, even in the case of unexpected power loss or system failure.
	* Autosave functionality will work at key gameplay moments, preventing significant progress loss.
* **System Integrity:**
	* The game will not perform unauthorized operations on the player's device, ensuring no interference with other applications or system files.
	* Resource management in the game engine will prevent memory leaks or overuse of system resources, ensuring smooth operation without crashes.
* **Player Well-being:**
	* The game will include options to adjust visual settings to reduce strain, such as brightness control and a mode for colorblind accessibility.
	* The random nature of dice rolls, and AI evolution will be balanced to ensure fairness.
# 4. UML and Use Case Descriptions
## 4.1 Use Case Diagram
 
![image](https://github.com/user-attachments/assets/edb430c8-de94-44b1-bac2-3ba7f08732cd)

Figure 1: Use case diagram.

## 4.2 Use Case Descriptions
**Play Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-01, Play |
| Primary Actor |	User |
| Secondary Actor |	System |
| Description |	The player selects the Play option to continue a previous game, start a new game, or return to the main menu. |
| Pre-Condition | * The player should be at the main menu screen. | 
| Main Flow | *	The player clicks the "Play" button from the main menu.<br> * he system will display the options: Continue, New Game, and Return.<br>  * Player selects one of the following:<br> 	* Continue: Resumes the last saved game.<br>  	* New Game: Begins the character creation process.<br>  	* Return: Returns to the main menu.  
| Post-Condition | * The game continues from the saved state, begins a new game, or returns to the main menu. | 
| Alternative Flow | -. |  
| Special Requirements |Smooth transition between game states and visual feedback for selected options. |
| Related Use Cases | UC-02,UC-04 |

**New Game Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-02, New Game |
| Primary Actor | User |
| Secondary Actor | System |
| Description | The player selects the New Game option to create a character by selecting a class/race and distributing attribute points. |
| Pre-Condition | * Player selects New Game from the Play menu.|
| Main Flow | * Player selects New Game.<br> * The system displays class and race options that affect attributes and gameplay.<br> * Player selects a class and race, and the system shows an Attribute Point Distribution screen.<br> * Player allocates attribute points and confirms choices.<br> * System shows a character preview screen.<br> * Player either starts the game or returns to the main menu. |
| Post-Condition | * The character is created, and the game begins, or the player returns to the main menu. |
| Alternative Flow | The player may return to the main menu without starting a new game. |
| Special Requirements | Real-time effects for attribute point allocation and visual character preview. |
| Related Use Cases | UC-01, UC-03 |

**Character Attribute Selection Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-03, Character Attribute Selection |
| Primary Actor | User |
| Secondary Actor | System |
| Description | The player allocates points to character attributes such as Strength, Dexterity, and Intelligence. |
| Pre-Condition | * The player is on the Attribute Point Distribution screen. |
| Main Flow | * System shows available attributes and point pool.<br> * Player allocates points to attributes.<br> * System shows real-time updates based on allocations.<br> * Player confirms or resets the allocation. |
| Post-Condition | * The character attributes are updated based on the allocation. |
| Alternative Flow | The player resets the allocation and redistributes points. |
| Special Requirements | Real-time feedback and visual updates for attribute allocation. |.| Related Use Cases | UC-02, UC-05 |
| Related Use Cases | UC-01, UC-05 |

**Continue Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-04, Continue |
| Primary Actor | User |
| Secondary Actor | System |
| Description | The player continues gameplay from the last saved state. |
| Pre-Condition | * A saved game exists. |
| Main Flow | * System checks for saved game data.<br> * The saved game is loaded. |
| Post-Condition | * Gameplay resumes from the saved state. |
| Alternative Flow | If no saved game exists, the system notifies the player. |
| Special Requirements | Quick and smooth game loading. |
| Related Use Cases | UC-02, UC-05 |

**In-Game Actions Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-05, In-Game Actions |
| Primary Actor | User |
| Secondary Actor | System |
| Description | The player performs actions such as movement, combat, and interaction during gameplay. |
| Pre-Condition | * The player has an active game session. |
| Main Flow | * Player inputs a command or action.<br> * The system processes the action and updates the game state accordingly. |
| Post-Condition | * The game state is updated based on the performed action. |
| Alternative Flow | The player may cancel or undo certain actions if allowed. |
| Special Requirements | Responsive input processing and minimal latency. |
| Related Use Cases | UC-03, UC-04, UC-06, UC-18, UC-27 |

**Peace Phase Actions Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-06, Peace Phase Actions |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case describes the actions and activities available to the player during the Peace Phase of the game. During this phase, the player can manage resources, trade, and perform other peaceful activities without engaging in combat. |
| Pre-Condition | * The game must be in the Peace Phase, and there should be no active combat or conflict. |
| Main Flow | * The game transitions into the Peace Phase.<br> * The player accesses the peace-related activities menu (e.g., manage resources, trade).<br> * The player selects an action (e.g., trading, managing resources).<br> * The system processes the selected action (e.g., updating resource counts, completing a trade).<br> * The player performs the selected peaceful activities (e.g., trades, upgrades, manages buildings).<br> * The system confirms the successful completion of actions or activities. |
| Post-Condition | * The player’s resources are updated based on the actions taken during the Peace Phase (e.g., resources are gained or spent, buildings are upgraded, trades are completed). |
| Alternative Flow | If the player does not have enough resources or is unable to perform a selected action, the system will notify the player and cancel the action. |
| Special Requirements | The player must not be in any active combat situation, and the game must be in the Peace Phase for these actions to be available. |
| Related Use Cases | UC-05, UC-07, UC-10, UC-09, UC-17 |

**Manage Inventory Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-07, Manage Inventory |
| Primary Actor | User, AI |
| Secondary Actor | System |
| Description | This use case describes how the player (or AI) manages their inventory, adds, removes, and organizes items. The player (or AI) selects, moves, or uses items in their inventory. |
| Pre-Condition | * The player (or AI) must have access to the inventory, and there must be at least one item in the inventory. |
| Main Flow | * The player (or AI) accesses the inventory menu.<br> * The system displays the player's (or AI’s) current items.<br> * The player (or AI) selects an item from their inventory.<br> * The player (or AI) chooses an action for the selected item (e.g., use, sell).<br> * The system performs the chosen action.<br> * The player (or AI) updates their inventory. |
| Post-Condition | * The player's (or AI's) inventory is updated based on the performed action, with the item either used, sold, or moved. The inventory count and item status are updated accordingly. |
| Alternative Flow | If there is not enough space in the inventory, the system displays a notification and informs the player (or AI) that the item cannot be added. |
| Special Requirements | The system must be able to correctly update the number, type, and condition of the items in the inventory. |
| Related Use Cases | UC-08, UC-06 |

**Equip Item Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-08, Equip Item |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case describes how the player equips an item to their character. The player can equip items such as weapons, armor, and accessories to enhance the character's abilities or improve stats. The system checks the player's inventory and the item’s requirements before allowing the player to equip it. |
| Pre-Condition | * The player must have an item in their inventory that can be equipped. |
| Main Flow | * The player accesses their inventory.<br> * The system presents the list of items in the inventory.<br> * The player selects the item they wish to equip.<br> * The item is equipped, and the player's stats or abilities are updated.<br> * The system updates the inventory, removing the equipped item from the available inventory items.<br> * The player’s character's visual representation is updated. |
| Post-Condition | * The item is equipped, and the character’s stats or abilities are updated. The item is no longer available in the inventory as it is now equipped. |
| Alternative Flow | - |
| Special Requirements | The system must handle equipment that has associated visual changes. |
| Related Use Cases | UC-07 |

**Attribute Point Distribution Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-09, Attribute Point Distribution |
| Primary Actor | User, AI |
| Secondary Actor | System |
| Description | This use case describes how the player (or AI) allocates attribute points to customize their character. Attribute points can be distributed across attributes such as Strength, Intelligence, Constitution, Dexterity, Charisma, and Luck, affecting various aspects of gameplay. |
| Pre-Condition | * The player (or AI) must have earned new attribute points and reviewed their character's current status. |
| Main Flow | * The player (or AI) checks their character's current status and available attribute points.<br> * The system presents an interface to allocate the attribute points.<br> * The player (or AI) distributes points across the following attributes:<br> - Strength: Increases damage dealt and enhances physical power.<br> - Intelligence: Boosts mana capacity and spell effectiveness.<br> - Constitution: Improves health points and survival chances.<br> - Dexterity: Enhances agility and reduces incoming damage.<br> - Charisma: Affects trading efficiency, improving buying and selling prices.<br> - Luck: Increases critical success chances in various gameplay aspects.<br> * The system saves the changes and displays the updated character status.<br> * The player (or AI) proceeds with other actions. |
| Post-Condition | * The player’s (or AI’s) attribute points have been allocated, and the character's updated status has been saved. |
| Alternative Flow | If points are left unused, the system notifies the player and encourages completing the allocation. |
| Special Requirements | The system should accurately calculate the impact of attributes on the player’s performance. |
| Related Use Cases | UC-06 |

**Select Buildings Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-10, Select Buildings |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case describes the process of selecting a building to interact with, upgrade, or use its functionalities. Actions include initiating construction, performing upgrades, or interacting with NPCs. |
| Pre-Condition | * The player must have access to the building interface, and the building must be visible and interactable. |
| Main Flow | * The player opens the game interface displaying buildings.<br> * The player clicks on a building they wish to select.<br> * The system highlights the selected building and displays available actions (e.g., upgrade, NPC interaction).<br> * The player selects an action.<br> * The system processes the action and provides feedback.<br> * The interaction concludes. |
| Post-Condition | * The building's status is updated based on the selected action (e.g., construction begins, upgrades initiated, or NPC interaction completed). |
| Alternative Flow | If resources are insufficient for the action, the system notifies the player and offers alternative options. |
| Special Requirements | The building must be interactable, and the player must have the resources required for actions like upgrades or construction. |
| Related Use Cases | UC-06, UC-13 |

**Construct Buildings Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-11, Construct Buildings |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case describes the phase where players construct buildings in their village during the peace period. Players use their available resources to select a building and place it in a suitable location. This action is only available during the peace period and is strategically important. Initially, only basic buildings can be constructed, which serve as the foundation for game progression. |
| Pre-Condition | * The player accesses the building menu or interface. |
| Main Flow | * The player selects a specific building type to construct.<br> * The game switches to building placement mode.<br> * The player chooses a suitable location for placement.<br> * The player clicks or taps on the selected location to initiate building placement. |
| Post-Condition | * The building construction is completed.<br> * The required resources are deducted from the player’s total resources. |
| Alternative Flow | If the player does not have enough resources, the game checks for sufficient resources before placement. If resources are insufficient, a notification is displayed, and the process is canceled. If an invalid location is selected, the game notifies the player and prompts for a new location. |
| Special Requirements | The player must have sufficient space and resources. The selected building must be placed in a suitable location, and infrastructure conditions must be met. |
| Related Use Cases | UC-10, UC-12 |

**Upgrade Building Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-12, Upgrade Building |
| Primary Actor | User, AI |
| Secondary Actor | System |
| Description | This use case describes the process where players upgrade existing buildings to enhance their avatars, granting them new abilities or stronger traits. The upgrade process depends on the player’s resources and progress. Upgraded buildings provide the player with improved features, enabling strategic game advancement. |
| Pre-Condition | * The player (or AI) has selected an existing building to upgrade.<br> * The player has sufficient resources and tools for the upgrade. |
| Main Flow | * The player (or AI) selects an existing building to upgrade.<br> * The player (or AI) accesses the upgrade option for the selected building.<br> * The game checks if sufficient resources and tools are available.<br> * If requirements are met, the upgrade is confirmed, and the process proceeds.<br> * The game completes the upgrade, and the building grants new abilities or powers. |
| Post-Condition | * The upgrade is completed, and the building grants new abilities or powers to the player. |
| Alternative Flow | If the player (or AI) lacks the necessary resources or tools, a notification is displayed, and the process is canceled. |
| Special Requirements | The player (or AI) must have the necessary resources for the upgrade. |
| Related Use Cases | UC-11, UC-10 |

**Interact with the NPC Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-13, Interact with the NPC |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case describes the process of the player interacting with NPCs. Interactions with NPCs can include trading, accepting quests, initiating dialogue, or other activities. |
| Pre-Condition | * The player must be in the vicinity of an NPC, and the related building must be dry to initiate interaction. |
| Main Flow | * The player clicks on a building or structure to open the interaction menu.<br> * The player selects the "Talk to NPC" option from the menu.<br> * The system displays available interaction options (e.g., trade).<br> * The player selects an interaction option.<br> * The system processes the selected option.<br> * The NPC interaction concludes. |
| Post-Condition | * The interaction is completed, and relevant changes (e.g., resources deducted, quests accepted) are reflected. |
| Alternative Flow | If the player lacks the necessary resources for trade, the NPC rejects the interaction. |
| Special Requirements | The related building must be dry in order to interact with the NPC. |
| Related Use Cases | UC-10, UC-14, UC-15, UC-16 |

**Craft Item Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-14, Craft Item |
| Primary Actor | User, AI |
| Secondary Actor | System |
| Description | This use case describes how the player (or AI) crafts a new item using available resources. Crafting is only possible if the blacksmith building has been constructed. The player selects the desired item, and the system deducts the required resources. Once crafting is complete, the new item is added to the player’s inventory. |
| Pre-Condition | * The blacksmith building must be constructed.<br> * The player (or AI) must have sufficient resources to craft the item. |
| Main Flow | * The player (or AI) accesses the crafting menu at the blacksmith building.<br> * The player (or AI) selects the item to craft.<br> * The game checks if the player has enough resources to craft the item.<br> * If sufficient resources are available, the game proceeds with crafting and deducts the resources.<br> * Upon completion, the crafted item is added to the player’s (or AI’s) inventory. |
| Post-Condition | * The crafted item is added to the player’s (or AI’s) inventory.<br> * The required resources are deducted. |
| Alternative Flow | If the player (or AI) does not have enough resources to craft the item, a notification is displayed, and the crafting process is canceled. |
| Special Requirements | * The blacksmith building must be constructed.<br> * The player (or AI) must have the necessary resources to craft the item. |
| Related Use Cases | UC-13 |

**Sell Item Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-15, Sell Item |
| Primary Actor | User, AI |
| Secondary Actor | System |
| Description | This use case describes the process of the player (or AI) selling an owned item through the market. The player selects an item from their inventory, and the market transaction occurs. After the sale, the player’s (or AI’s) resources are increased by the item’s selling price. |
| Pre-Condition | * The player (or AI) must have the item they wish to sell in their inventory. |
| Main Flow | * The player (or AI) accesses the market.<br> * The player (or AI) selects the item to sell.<br> * The game checks the selling price of the item and the available resources.<br> * If the transaction is valid, the sale proceeds.<br> * After the sale, the player’s (or AI’s) resources are increased, and the item is removed from the inventory. |
| Post-Condition | * The sale is completed.<br> * The player's (or AI’s) resources are increased, and the item is removed from their inventory. |
| Alternative Flow | If the item cannot be sold, the game notifies the player (or AI) and cancels the sale. |
| Special Requirements | The player (or AI) must have the item in their inventory that they wish to sell. |
| Related Use Cases | UC-13 |

**Buy Item Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-16, Buy Item |
| Primary Actor | User, AI |
| Secondary Actor | System |
| Description | This use case describes how the player (or AI) buys a new item from the market, which is already established at the start of the game. The player selects an item and purchases it using available resources. After a successful purchase, the item is added to the player’s (or AI’s) inventory. |
| Pre-Condition | * The player (or AI) must have sufficient resources for the purchase. |
| Main Flow | * The player (or AI) accesses the market.<br> * The player (or AI) selects the item to purchase.<br> * The game checks if the player has enough resources.<br> * If sufficient resources are available, the required amount is deducted from the total.<br> * The purchased item is added to the player’s (or AI’s) inventory. |
| Post-Condition | * The item is added to the player’s (or AI’s) inventory.<br> * The player’s (or AI’s) resources are updated accordingly. |
| Alternative Flow | If the player (or AI) lacks enough resources, the game shows a notification, and the purchase is canceled. |
| Special Requirements | The player (or AI) must have sufficient resources for the purchase. |
| Related Use Cases | UC-13 |

**End Phase Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-17, End Phase |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case outlines the process of completing the current phase of the game and preparing for the next. Once the player completes the current phase, the game transitions to the next phase. |
| Pre-Condition | * The player must have completed all requirements for the current phase. |
| Main Flow | * The system checks if the current phase is complete.<br> * The player is notified that the phase is finished.<br> * The system records the player’s progress.<br> * Necessary preparations for the next phase are made.<br> * Once the end phase is completed, the game is ready to transition to the next phase. |
| Post-Condition | * The player's progress is recorded, and preparations for the next phase are completed. |
| Alternative Flow | If the phase is incomplete or the requirements are not met, the system informs the player and provides guidance on completing the phase. |
| Special Requirements | The system must accurately record the player's rewards and progress. |
| Related Use Cases | UC-18, UC-06 |

**War Phase Actions Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-18, War Phase Actions |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case outlines the actions the player can perform during the war phase. The player can gather materials, engage in combat, or participate in tournaments. These actions influence the outcomes of the war phase. The system processes the player’s input and provides feedback. |
| Pre-Condition | * The war phase must be active.<br> * The player must be able to make choices based on the current phase. |
| Main Flow | * The system starts the war phase and presents the player with an overview of the battlefield or available options.<br> * The player chooses an action (e.g., Gather Materials, Go to the Colosseum, or other strategic options).<br> * The system processes the action, considering factors such as resources, environmental conditions, AI actions, and player stats.<br> * If "Gather Materials" is selected, the system rolls a d20 die to determine:<br> - Whether an encounter occurs.<br> - The multiplier for gathered materials (0.5x, 1x, 2x).<br> * If an encounter occurs, the player can choose to:<br> - Flee: A d20 die is rolled to check for success. If successful, materials are safely collected (1x).<br> - Engage in combat: A turn-based combat scene is initiated.<br> * If "Go to the Colosseum" is selected, the player participates in a gladiator tournament, fighting sequential opponents.<br> * After each action’s outcome, the player evaluates the results and chooses the next step.<br> * The system ends the war phase, calculates the final outcomes, and prepares for the next phase. |
| Post-Condition | * The war phase ends, and the player’s actions and decisions are recorded.<br> * The system calculates the final outcomes and prepares for the next phase. |
| Alternative Flow | If a sudden event occurs, the system dynamically adjusts the results and informs the player. |
| Special Requirements | The system must generate realistic and dynamic war outcomes based on the player’s stats and decisions. |
| Related Use Cases | UC-05, UC-17, UC-20 |

**Gather Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-19, Gather |
| Primary Actor | User, AI |
| Secondary Actor | System |
| Description | This use case determines the type and number of enemies the player (or AI) will encounter during a gathering action. It specifies which enemies will appear and how many. |
| Pre-Condition | * The player (or AI) interacts with a section of the game where enemy selection occurs. |
| Main Flow | * The system determines the types and numbers of enemies using dice rolls.<br> * The selected enemies and their numbers are displayed to the player (or AI). |
| Post-Condition | * The player (or AI) proceeds to fight the selected enemies. |
| Alternative Flow | If the player uses a special item or ability, it may affect the type and number of enemies. For instance, using a "hard level" item could result in stronger enemies appearing. |
| Special Requirements | The results of the gathering action should be communicated to the player with visual and sound effects. |
| Related Use Cases | UC-18, UC-21 |

**Go to Colosseum Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-20, Go to Colosseum |
| Primary Actor | User, AI |
| Secondary Actor | System |
| Description | This use case involves the player (or AI) choosing one of three options in the Colosseum: Encounter, Gladiator, or King. By selecting one of these, the player enters the arena and engages in battle based on the chosen difficulty level. Each option offers a unique challenge, encouraging strategic decision-making. |
| Pre-Condition | The player (or AI) decides to enter the arena. |
| Main Flow | * The system presents three options: Encounter, Gladiator, or King.<br> * The player (or AI) selects their desired challenge.<br> * The system determines the appropriate difficulty and enemies for the chosen option and initiates the battle. |
| Post-Condition | The player (or AI) proceeds with the chosen strategy to succeed in the battle. |
| Alternative Flow | If the player (or AI) loses the battle, they can return to the arena, select a different option, or try a new strategy. |
| Special Requirements | Unique enemy structures and strategies must be designed for each type of combat. |
| Related Use Cases | UC-18, UC-21 |

**Combat Actions Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-21, Combat Actions |
| Primary Actor | User, AI |
| Secondary Actor | System |
| Description | This use case occurs when the player (or AI) engages in turn-based combat. During the battle, the player has multiple tactical options, including attacking with an equipped weapon, using scrolls or mana for powerful skills, repositioning, waiting and observing the enemy's next move, or adopting a defensive stance to reduce incoming damage. |
| Pre-Condition | The player (or AI) decides to enter turn-based combat. |
| Main Flow | * The player (or AI) enters the battle scene.<br> * The system presents the tactical options to the player (or AI).<br> * The player (or AI) selects an action based on the current situation (attack, defense, skill use, movement, waiting, etc.).<br> * The chosen action affects the battle's outcome. |
| Post-Condition | The player's (or AI's) selected tactic impacts the outcome of the battle. |
| Alternative Flow | If the player (or AI) chooses to attack and the attack is successful, but the enemy counters and returns the attack, the player may take damage, but the battle continues. |
| Special Requirements | * Visual and sound effects should be customized to the action (e.g., sword attack, magic use).<br> * The success of actions depends on the player's (or AI's) abilities and resources (e.g., mana, stamina).<br> * Enemy reactions should dynamically respond to the player’s (or AI's) actions.<br> * Actions should be flexible, allowing the player (or AI) to change their strategy during combat. |
| Related Use Cases | UC-19, UC-20, UC-22, UC-23, UC-24, UC-25 |

**Attack Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-22, Attack |
| Primary Actor | User, AI |
| Secondary Actor | System |
| Description | In turn-based combat, the player (or AI) can attack an enemy using an equipped weapon. This action deals damage to the enemy and affects the course of the battle. |
| Pre-Condition | The player (or AI) has equipped a weapon for the attack. |
| Main Flow | * The player (or AI) selects the "attack" option to use the weapon.<br> * The system calculates the damage based on the player's (or AI's) attack power and the enemy's defense.<br> * The attack is applied to the enemy, and the damage is displayed. |
| Post-Conditions | The enemy reacts to the damage received. |
| Alternative Flow | If the player's (or AI's) weapon is damaged or there is not enough power to attack (e.g., low durability or lack of skill), the player cannot attack. In this case, the player must choose another action, such as defense or using a skill. |
| Special Requirements | * Attack success percentage should be proportional to the player's (or AI's) attack power and the enemy's defense value.<br> * Attack animations and effects should be customizable according to the attack type (e.g., sword attack, arrow shooting).<br> * Sound and visual effects should align with the attack type. |
| Related Use Cases | UC-21 |

**Defend Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-23, Defend |
| Primary Actor | User, AI |
| Secondary Actor | System |
| Description | In turn-based combat, the player (or AI) can reduce incoming damage by taking a defensive stance. This minimizes the damage received from enemy attacks. |
| Pre-Conditions | The player (or AI) selects the "defend" option. |
| Main Flow | * The system reduces the damage based on the player’s (or AI’s) defense power.<br> * The enemy's attack is applied to the player (or AI) in the defensive stance. |
| Post-Conditions | The player takes less damage as a result of the defensive stance. |
| Alternative Flow | If the player (or AI) does not have enough resources (e.g., mana or skills) for defense, the defense fails, and the player takes damage. |
| Special Requirements | * The defense mechanism should dynamically calculate defensive strength (e.g., based on armor, skills, or temporary buffs).<br> * Defensive animations and visual effects can be customized based on the type of defense (e.g., shield, positioning).<br> * Appropriate feedback should be given when defense fails. |
| Related Use Cases | UC-21 |

**Use Skill Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-24, Use Skill |
| Primary Actor | User, AI |
| Secondary Actor | System |
| Description | The player (or AI) can use powerful skills during combat by utilizing scrolls or mana. These skills can affect the enemy or provide advantages to the player. |
| Pre-Condition | The player (or AI) has a skill and the necessary resource (mana or scroll). |
| Main Flow | * The player selects the "use skill" option.<br> * The system considers the effect of the selected skill and the required resource (mana or scroll).<br> * The skill's result applies damage to the enemy, provides defense, or grants another advantage to the player (or AI). |
| Post-Condition | After using the skill, the resource level (mana or scroll) decreases. |
| Alternative Flow | If an error occurs during skill use (e.g., incorrect skill selection or target), the skill fails. The player will spend the resource but the skill will have no effect. |
| Special Requirements | * Visual effects and sounds during skill use should be customized based on the skill type (e.g., magic damage, armor break, speed increase).<br> * The effect of skill use should vary depending on the skill type and the resource used.<br> * The skill success percentage should depend on the player's (or AI's) skill level and resource amount. |
| Related Use Cases | UC-21 |

**Flee Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-25, Flee |
| Primary Actor | User |
| Secondary Actor | System |
| Description | The player (or AI) attempts to flee from a battle or dangerous situation to avoid defeat or damage. |
| Pre-Conditions | The player presses the flee button. |
| Main Flow | * The user is informed of the consequences if they escape. |
| Post-Conditions | The player either escapes successfully or continues the encounter after a failed attempt. |
| Alternative Flow | The player does not select the flee option and continues the combat/danger scenario. |
| Special Requirements | * Clear notification of success/failure and immediate transition to safe locations on success. |
| Related Use Cases | UC-21 |

**Credits Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-26, Credits |
| Primary Actor | User |
| Secondary Actor | System |
| Description | The player views information about the development team and contributors. |
| Pre-Condition | The player is on the main menu screen. |
| Main Flow | * Player clicks on the "Credits" button.<br> * The system displays a list of contributors.<br> * Player scrolls through or exits to return to the main menu. |
| Post-Condition | The player views the credits or returns to the main menu. |
| Alternative Flow | - |
| Special Requirements | The credits list should be easy to read and navigate. |
| Related Use Cases | UC-30 |

**Settings Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-27, Settings |
| Primary Actor | User |
| Secondary Actor | System |
| Description | The player adjusts game settings such as effects, music, and graphic quality. |
| Pre-Condition | The player is on the main menu screen. |
| Main Flow | * Player clicks on the "Settings" button.<br> * The system displays options: Effects, Music, Graphic Quality, and Return.<br> * Player adjusts settings and confirms or selects Return to go back. |
| Post-Condition | Changes are applied (if selected) or the player returns to the main menu. |
| Alternative Flow | - |
| Special Requirements | - |
| Related Use Cases | UC-29, UC-28, UC-05 |

**Adjust Sound Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-28, Adjust Sound |
| Primary Actor | User |
| Secondary Actor | System |
| Description | The player adjusts sound settings such as effects and music volume. |
| Pre-Condition | The player is on the Settings screen. |
| Main Flow | * System shows sound options.<br> * Player adjusts sliders.<br> * System applies changes in real-time or upon confirmation. |
| Post-Condition | The sound settings are updated. |
| Alternative Flow | - |
| Special Requirements | Real-time audio feedback for sound adjustments. |
| Related Use Cases | UC-27, UC-29 |

**Adjust Graphics Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-29, Adjust Graphics |
| Primary Actor | User |
| Secondary Actor | System |
| Description | The player adjusts graphic settings such as quality and resolution. |
| Pre-Condition | The player is on the Settings screen. |
| Main Flow | * Player selects a graphical setting.<br> * System applies changes in real-time or upon confirmation. |
| Post-Condition | The graphical settings are updated. |
| Alternative Flow | - |
| Special Requirements | Real-time preview of graphical changes. |
| Related Use Cases | UC-27, UC-28 |

**Show Contributors Use Case Description**
| Elements | Details |
| --- | --- |
| ID and Name | UC-30, Show Contributors |
| Primary Actor | User |
| Secondary Actor | System |
| Description | The player views a list of contributors from the Credits menu. |
| Pre-Condition | The player is present in the main menu screen. |
| Main Flow | * The player clicks on the button marked "Credits"<br>* The system will show the players a list of names and their corresponding roles.<br>* The player then has the option to go back and browse that list.<br>
| Post Condition | Player has either seen who all are the contributors or has gone back to the main menu. 
| Alternative Flow | - |
|Special Requirements |List of contributors: The list of contributors has to be neat readable format. |
| Related Use Cases | UC-26 |

# 5. Planning
## 5.1 Team Structure
* Doç. Dr. Gül TOKDEMİR - Advisor 
* Dr. Öğr. Üyesi Talha KARADENİZ - Advisor 
* Arş. Gör. Sezer UĞUZ - Advisor 
* Dorukhan YILDIZ – Designer, Developer 
* Sezer Can EKİZ- Developer
* Ömer YURTALAN - Developer 
* Semih OĞUZ- Developer

## 5.2 Estimated Schedule
![image](https://github.com/user-attachments/assets/f350ecb8-4a95-4ce8-b2f3-be2b437754b5)
Figure 2: Work Plan.

## 5.3 Process Model
![image](https://github.com/user-attachments/assets/ff9acf90-500f-44d3-8150-1e31006d7f78)
Figure 3: Agile Methodology.

# 6. Conclusion
This SRS provides the basic document that outlines the objectives, features, and technical requirements of the game. It emphasizes how the game merges new game mechanics, such as strategic actions and decisions, dice combats, and a human-like adaptive AI opponent. Each requirement outlined in this document shall guide the development team. It also ascertains that collaboration among team members and stakeholders is clearly elaborated on. This paper will provide one common understanding, scope, and a set of constraining parameters from which to refer for the continued phases of a project, that is, implementation, testing, up to deployment.
