# Software Design Document for Rule and Munus
# 1. Introduction
## 1.2 Purpose of this Document
This document serves as a bridge between the conceptual overview provided in the Game Design Document (GDD) and the technical specifics required for software development. While the GDD outlines the narrative, gameplay mechanics, and artistic vision of "Rule and Munus," this document complements it by explaining the technical architecture, algorithms, and implementation strategies necessary to develop the game.
We can divide the purpose of the document as follow:
1. **Guide Development:** Provide a structured framework for developers, enabling the transition from design concepts to functional implementation.
1. **Ensure Consistency:** Ensure alignment between the game’s vision and the technical execution by defining specifications and technical solutions.

By combining the creative aspects of the GDD with the technical roadmap of the SDD, this document ensures that aspects of "Rule and Munus" adheres to its game design, gameplay, and technical design.

## 1.3 Scope of the Project
"Rule and Munus" is a turn-based strategy game blending elements of tactical RPGs and roguelikes, set in an fluent, isometric 2D world. The gameplay revolves around two core phases: “Peace Phase” and “War Phase”.
Highlight of the game is the adaptive AI system controlling the King of the Gladiators. This AI evolves in parallel with the player, analyzing their strategies and growing in strength to provide a continuously challenging experience. Dice-based mechanics add an element of chance, influencing everything from crafting outcomes to combat scenarios. The project aims to offer a rich, replayable experience that combines strategic depth, engaging, and dynamic gameplay.

# 2. Team Information
* **Doç. Dr. Gül TOKDEMİR** - Advisor
* **Dr. Öğr. Üyesi Talha KARADENİZ** - Advisor
* **Arş. Gör. Sezer UĞUZ** - Advisor
* **Dorukhan YILDIZ** – Designer, Developer
* **Sezer Can EKİZ** - Developer
* **Ömer YURTALAN** - Developer
* **Semih OĞUZ** - Developer

# 3. Glossary
| Term | Description |
| --- | --- |
| AI (Artificial Intelligence) | A computational system designed to mimic human-like decision-making. In this game, the King of the Gladiators is controlled by a human-like AI that adapts to player actions. |
| Action Points (AP) / Stamina | A resource consumed by the player or AI during combat to perform actions such as attacking, defending, or using skills. |
| Dice Mechanics | A feature where dice rolls determine the success of actions, quality of crafted items, and outcomes of events. Examples include d20 for material gathering and d100 for item crafting quality. |
| Encounter | A random event during the War Phase, where the player faces an enemy or gathers materials based on dice roll outcomes. |
| Heuristic-based Decision-making | A method used by the game’s AI to make decisions based on simplified rules rather than complex calculations, balancing performance and adaptability. |
| Isometric | A visual perspective used in the game to present the town and combat scenes, offering a pseudo-3D appearance on a 2D plane. |
| Peace Phase | The gameplay phase focused on town management, crafting, and character development. |
| Roguelike | A sub-genre of games characterized by procedurally generated challenges, randomness, and a high degree of replayability. |
| Stat Points | Points allocated by players to improve their character’s attributes, such as Strength, Dexterity, or Intelligence, enhancing performance in combat and other activities. |
| Turn-based Combat | A combat system where players and opponents take turns performing actions based on available resources like action points. |
| War Phase | The gameplay phase where players gather materials, engage in combat, or participate in the Colosseum. |
| User Interface (UI) | The visual and interactive components of the game that allow players to perform actions, manage inventory, and navigate game menus. |

# 4. Scope of the Project
## 4.1 Inspirations
"Rule and Munus" draws inspiration from several notable games, integrating their best features to create a unique and engaging experience:
1.	**Swords and Sandals:**
	* **Features adapted:** Gladiatorial combat and character progression mechanics.
	* **Implementation:** Incorporation of gladiatorial tournaments and a dynamic progression system.
2.	**Loop Hero:**
	**Features adapted:** Town-building and resource management elements.
	* **Implementation:** Players can construct and upgrade buildings, manage resources, and craft items.
3.	**Dungeons and Dragons:**
	* **Features adapted:** Dice mechanics and fantastic themes.
	* **Implementation:** Dice rolls influence combat, crafting, and resource gathering, adding randomness and depth. Fantastic themes such as character attributes, classes, races and skills.
4.	**Divinity 2: Original Sin:**
	* **Features adapted:** AI opponents and turn, and action point-based combats.
	* **Implementation:** Decisions of AI opponents of Divinity are strategic, and situation based that’s what we wanted from our AI “King of the Gladiators”. Combat scene has its own turn mechanic and opponents of both sides will take actions based on their stamina like action point.
5.	**Sid Meier's Civilization VI:**
	* **Features adapter:** Turn-based strategy.
	* **Implementation:** Peace and War Phases are our main turns that player will take actions depending on the current phase. 
These inspirations provide the foundation for "Rule and Munus" while allowing the team to innovate on established mechanics.

## 4.2 Theme/Genre/Concept
* **Theme:**
	* A high-fantasy world where players take on the role of an exiled hero rebuilding their life in a foreign land.
* **Genre(s):**
	* Turn-based strategy, tactical RPG, and roguelike.
* **Concept:**
	*Combining strategic decision-making in town-building and resource management with engaging turn-based combat and a dynamically evolving AI opponent. The game emphasizes replayability through its procedural generation and dice-based mechanics.

## 4.3 Targeted Platforms and Audience
* **Platforms:**
	* PC (primary development focus), with potential for console support in the future.
* **Audience:**
	* Lovers of tactical RPGs, turn-based strategy games, and roguelikes.
	* Players who enjoy fantasy themes and strategic gameplay.
	* Steam users that are seeking innovative single-player experiences.

## 4.4 Monetization Model
"Rule and Munus" will adopt a straightforward monetization model:
* The game will be published on Steam as a premium product.
* Players can purchase the game for a one-time cost, granting full access to all features and content.
* No microtransactions or additional purchases will be required, ensuring a fair and complete experience for all players.
# 5. Game Design
## 5.1 Story
 Depending on the main story, the player’s character is exiled from the Kingdom of Gladiators by the King and takes refuge in a town and is elected Mayor as the time passed. Players create a character based on his/her preferences (class, race, name etc.) and the game starts in this small town that can be named in the beginning, at Peace Phase with some initial items and materials. Main questline is defeating all opponents at the coliseum, climbing stages till facing with the “King of the Gladiators” and defeating him to overcome exile.

________________________________________
## 5.2 Game Structure
"Rule and Munus" is structured around two primary gameplay phases:
1.	Peace Phase:
	* Players assume the role of a town’s mayor, focusing on resource management, town-building, and character progression. Actions include constructing and upgrading buildings, crafting and trading items, and allocating stat points to improve their character’s abilities and prepare their character for upcoming challenges.
2.	War Phase:
	* Players explore the world, gather materials, and engage in turn-based combat with encounters ranging from regular enemies to the ultimate AI-driven antagonist, the King of the Gladiators. Players can also compete in gladiatorial tournaments at the Colosseum, climbing ranks to face progressively stronger foes.

These phases are interconnected, with the outcomes of one directly impacting the other. This cyclical structure encourages strategic planning and adaptability.

## 5.3 Character
### 5.3.1 Player Definitions: 
Player is the controller of the main character of the story. It has the following properties:
* **Inventory**
* **Stats**
* **Attributes**
* **Actions**
Basically, player is the mayor, gatherer, fighter and strategist.

### 5.3.2 Player Properties 
**Inventory:**
* Helmet, Chest plate, Leggings, Ring, Necklace, Scrolls, Firsthand and Secondhand weapon are the equipment slots.
* Every slot is a tag. Tagged items are stored in the inventory by default. Player must equip the items.
* Materials are stored in the inventory by default just for inspection.

**Stats:**
* **Strength:** Increases the damage of hitting with equipped item.
* **Intelligent:** Increases the max amount of Mana Points and damage of Skills.
* **Constitution:** Increases the max number of Health Points.
* **Dexterity:** Increases the amount of neglected damage while defending.
* **Charisma:** Decreases the value of buying an item and increases the value of selling an item on the market.
* **Luck:** Increases the chance of hitting, amount of gathered materials, chance of looting high-quality items, chance of crafting high quality items.
**Attributes:**
* **Health** depends on the Constitution. It can be regenerated by skills. Remaining health will be transferred to next turn at War Phase. Player can refill it by ending the War Phase.
* **Mana** depends on the Intelligent. Remaining mana will be transferred to next turn at War Phase. Player can refill it by ending the War Phase
* **Stamina** is constant at 80. Starts with 60 points at the beginning of combat. Unspent stamina will be added on the next turn but will not exceed 80.
________________________________________
## 5.4 Actions
"Rule and Munus" features a variety of player actions as outlined in the GDD:
* Town Management:
	* Build new buildings.
	* Upgrade existing buildings.
	* Craft new items.
	* Sell and buy items at the market.
	* Allocate stat points to improve character attributes.
* Combat Actions:
	* Attack using equipped weapons.
	* Defend to reduce incoming damage.
	* Use skills powered by mana or scrolls.
	* Move strategically within the combat grid.
	* End turn after using available stamina.
* Resource Gathering:
	* Roll dice to determine material collection outcomes or trigger encounters.
	* Attempt to flee or engage in combat if encounters occur.
* Dice Rolls:
	* Use d20 rolls for material gathering and combat escape attempts.
	* Use d100 rolls to determine the quality of crafted items.
These actions combine strategic decision-making with randomness, enhancing replayability and engagement of the game.
________________________________________
## 5.5 Objective
The primary objectives for players in "Rule and Munus" are:
* **Win Condition:**
	* Defeat the King of the Gladiators, the AI-driven antagonist, in the final Colosseum battle.
* **Lose Condition:**
	* Although there is no permanent game-over state, players face setbacks such as losing resources and progress if defeated in combat. These setbacks challenge players to refine their strategies and try again.
________________________________________
## 5.6 Gameplay
"Rule and Munus" offers a cyclical gameplay loop blending strategic planning and tactical execution:
* During the Peace Phase, players develop their town, enhance their character, and prepare resources for upcoming challenges.
* In the War Phase, players venture into the world, gather materials, and face turn-based combat scenarios influenced by dice mechanics.
* Participation in gladiatorial tournaments provides high-risk, high-reward opportunities to advance the story and character progression.
This dynamic gameplay loop, supported by adaptive AI and procedural elements, ensures a challenging and engaging experience for players.

# 6. Software Design
## 6.1 Component-Based Architecture
This architecture in system design refers to a methodology where software is built by assembling pre-defined, reusable components. Each component encapsulates a specific piece of functionality or behavior, with well-defined interfaces that govern how components interact with each other. This approach promotes modularity, flexibility, and reusability in software development. [[1]](#References)

The reason we chose this architecture is to ensure that the system is modular, flexible, and sustainable. Component-Based Architecture allows components to be developed and tested independently. This enables each component to be designed more efficiently by focusing on its specific functionality. Additionally, the reusability of components speeds up the development process and reduces maintenance costs. In the long run, this approach will make system maintenance and expansion easier and more efficient.

## 6.2 Decomposition
### 6.2.1 Building Construction
Building construction is an important gameplay mechanism that allows players to unlock new features and functions in the game world. This includes gaining access to interactions with relevant NPCs, such as shops, training areas, or quest-giving characters. Buildings also serve as symbols of the player's progress and strategic decisions. For example, constructing a forge allows for weapon crafting, offering the player new strategic options.
### 6.2.2 Character Attributes
Character attributes define the core abilities of each player character and have a significant impact on gameplay. These attributes include:
* **Class:** Determines the character's role and shapes their abilities and playstyle (e.g., Warrior, Mage, Archer).
* **Race:** Offers diversity and provides special bonuses (e.g., Elves gain agility bonuses, Dwarves are more efficient at mining).
* **Attribute:** Strength, Intelligence, Constitution, Dexterity, Charisma, and Luck are attributes that affect a character's success in combat and other actions. Strength increases melee damage, Intelligence boosts mana points and the power of skills, Constitution affects maximum health points, Dexterity reduces damage taken during defense, Charisma provides an advantage in negotiations and influences the buying and selling value of items, and Luck improves attack accuracy and the amount of materials gathered.
#### 6.2.3 Combat Actions
Combat actions represent the mechanics of battle and encounters within the game. The core actions include:
* **Attack:** The character initiates an attack, supported by their stats and the weapon used.
* **Defense:** This involves using shields, dodging, or reducing incoming damage through counterattacks.
* **Movement:** Tactical positioning, such as surrounding the enemy or retreating.
* **Use Skill:** Using special abilities such as magic, buffs, or control effects, typically consuming resources like mana or energy.
* **End Turn:** After using available stamina, the turn ends, and any unused stamina will be carried over to the next round, but will not exceed the maximum limit.
### 6.2.4 Resource Management
Resource management challenges players to effectively gather and allocate resources. The core elements of this system include:
* Gathering: Players collect materials by rolling a d20 dice. The roll determines the amount of materials gathered, influenced by a multiplier (e.g., 0.5x, 1x, 2x). This mechanic shapes the quantity and variety of resources players can acquire.
* Spending: Players use gathered resources to build structures, craft items, or enhance abilities. Effective resource management requires balancing short-term needs with long-term objectives, ensuring sustainable progress in the game.

### 6.2.5 Artificial Intelligence (AI)
The AI influences the game by controlling gladiators and bosses, especially in the Colosseum tournaments. Each stage has gladiators and a boss, with the final boss, "King of the Gladiators," using a dynamic AI that grows stronger as the player progresses. The AI adapts to the player’s tactics, improving its strength and kingdom based on shared actions like gathering and crafting.
In combat, the AI reacts to the player’s strategies, adjusting its actions to create a challenging experience. The AI also develops its own resources, making each encounter more difficult as it learns from the player's actions. The "King of the Gladiators" represents the ultimate challenge, with the AI becoming more formidable as the game advances.

## 6.3 Class Diagram
![WhatsApp Image 2024-12-27 at 21 17 02_c4e83a0a](https://github.com/user-attachments/assets/3c44d014-25a5-4e1b-af34-30ac1a1d9fac)

## 6.4 Activity Diagram
![WhatsApp Image 2024-12-27 at 13 47 50_401d4b23](https://github.com/user-attachments/assets/f00fcc91-89b9-4b9c-97a8-d47165283b15)


# 7. User Interface Design (UI)
## 7.1 Main Menu
![image](https://github.com/user-attachments/assets/e0298d95-7277-4d82-9a4a-92ab4f5e4bc9)


## 7.2 Play
![image](https://github.com/user-attachments/assets/daf12be4-9170-4344-8ea7-962d5d6ddefd)

## 7.3 Credits
![image](https://github.com/user-attachments/assets/9e670f2c-559d-4dde-b745-0a70873fafd3)

## 7.4 Settings
![image](https://github.com/user-attachments/assets/80400450-a2d3-4d62-8b5a-2390309b3985)

## 7.5 New Game
![image](https://github.com/user-attachments/assets/dd7cc0cd-7570-4368-a734-8dee712b3120)

## 7.6 Peace Phase
![image](https://github.com/user-attachments/assets/604f96b8-07ca-4dd5-966d-2e0b43491b08)

## 7.7 War Phase
![image](https://github.com/user-attachments/assets/1cdff4e6-9fac-4231-b273-19845b3bdda3)

## 7.8 War Phase (Gathering)
![image](https://github.com/user-attachments/assets/adca13b1-57da-462a-bf2c-72cfc6403178)

## 7.9 Combat (Interrupted Gathering)
![image](https://github.com/user-attachments/assets/ee5e6fc8-20a4-4747-a74c-24bfe26b46be)

## 7.10 Coliseum
![image](https://github.com/user-attachments/assets/b272ded6-c8bc-42bc-b953-4b48a64e9bba)

## 7.11 Combat (Coliseum)
![image](https://github.com/user-attachments/assets/c51a1d61-cb71-42a3-a039-0bc1d4a75f29)

# Reference
[1] https://www.geeksforgeeks.org/component-based-architecture-system-design/