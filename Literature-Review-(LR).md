# Rule and Munus Literature Review

# 1. Abstract
Our research work is in understanding and defining artificial intelligence in game development, with a core focus on AI techniques, machine learning, and reinforcement learning, that can improve the experience of players in gaming. We review the evolution of AI in gaming, including tools, game genres, and our core features. We discuss choosing Unity as the core game engine due to its advanced AI integration capabilities, cross-platform support, and scalability for complex AI systems. We also go into some industry statistics regarding popular game genres and development tools, such as TBS games, tactical RPGs, and roguelikes, to support strategic design choices. This review gives a basis for our AI game development project by reviewing the current projects in place with their features, pointing toward our objectives in innovation, placing in the market, and differentiation in the gaming industry.[[1]](#References)

# 2. Introduction
In the last period of time, artificial intelligence blew on new winds into game development, upgrading traditional gameplay and innovative methods of holding the players' interest with adaptive gameplay, procedural content generation, and smart NPC behavior. This review intends to discuss several approaches, techniques, tools, and technologies at a modern game developer's disposal concerning the use of AI. We start by overviewing the existing AI-driven projects, discussing their goals, technologies, and common challenges. Another important focus of is the evaluation of various game development tools and game engines, comparing popular platforms such as Unity, Unreal Engine, CryEngine, and others, with a particular emphasis on Unity's AI capabilities. The analysis of preferred genres, tools, and design strategies is achieved through statistical data; hence, the understanding of market trends shall guide us in developing our project. This literature review further looks at those projects which acted as our inspirations and highlights areas we plan to improve. The end goal is to contribute to AI in gaming by working on a project that will integrate AI capabilities with an accessible and engaging user experience in gaming, especially for Steam users. 

# 3. Evaluation of Game Development
Game development has evolved through advances in design paradigms, tool development, and strategies for engaging players, resulting in a wide range of genres and mechanics. Most reviews today assess how technical complexity balances out the player's experience in genres such as turn-based strategies, roguelikes, and tactical RPGs, which rely on strategic depth and replayability. Iterative development, AI implementation to offer dynamic challenges, and user-oriented design are highly emphasized in research with respect to long-term engagement. 
## 3.1. Aim of Existing Projects
Most modern game projects try to engage players more and more with interactive storylines and decision-making mechanics. Games like "Loop Hero" focus on town-building and resource management, where progression is integral. In contrast, "Sid Meier's Civilization VI" is all about long-term strategy, enabling players to shape entire civilizations. Projects also try to include innovative AI, which in itself is a challenge, as in the case of "Divinity 2: Original Sin 2," where NPCs and enemies adjust to player actions, thus enriching the game. 

## 3.2 General Information on Tools, Genres, and Features
* **Tools:** Popular game engine Unity lets developers create complex mechanics and great visuals with wide scripting support; usually, C# is used in projects made with Unity. 
* **Genres:** In turn-based strategy games and tactical RPGs, the key elements are usually player decision-making and resource management, often along with roguelike elements like randomization and permadeath to ensure replayability. 
* **Features:** Key features include AI-driven combat, town-building mechanics, inventory management, and character customization. In "Rule and Munus," town development and strategic combat with dice rolls define player progression, mirroring features from games like "Swords and Sandals" and "Dungeons and Dragons."

# AI in Game Development
## 4.1 What is AI?
AI is a technology area that outlays computers and machines to perform tasks that typically require human intelligence, including learning, comprehension, problem-solving, decision-making, creativity, and autonomy. [[1]](#References) Not only does AI perform complex tasks, but it also updates itself, an evolutionary process of learning in nature. Nowadays, it is increasingly well-known to open new possibilities, especially in game design, character development, and player behavior analysis. 
## 4.2 Machine Learning and Its Working Principle
Machine learning is a subset of artificial intelligence and computer science that imparts the abilities of human learning to machines using data and algorithms. A generic ML algorithm basically comprises three components: a decision process for pattern recognition, an error function to evaluate the accuracy of prediction, and a model optimization process that keeps adjusting weights to enhance the accuracy of the model. The algorithm iteratively updates itself based on training data to make more accurate predictions over time. [[2]](#References)

### 4.2.1 Reinforcement machine learning
The reinforcement machine learning model is similar to the supervised learning technique, except that the algorithm isn't trained using sample data. It learns while it goes by a method of trial and error. A series of rewards will be reinforced to build up the best recommendation or policy for a given problem. [[2]](#References)
Reinforcement learning is commonly used in games to train AI agents to make decisions in dynamic environments. By interacting with the game, the AI learns from the outcomes of its actions—receiving rewards for successful moves and penalties for mistakes. This learning process allows the AI to improve its strategies over time, making it adaptable enough to compete with human players. Video games are already using reinforcement learning, in which the AI continuously updates its behavior looking for the optimal performance. 

## 4.3 What is AI for gaming?
AI in gaming means the integration of techniques and technologies from artificial intelligence into video games to make gameplay more dynamic, responsive, and immersive. [[3]](#References)
 AI in games is intended to provide players with a more interactive and realistic experience. AI controls the behavior of characters in the game; it responds appropriately and in real time to the actions of the player. This is more apparent in smart enemies and richer, more natural interactions with game worlds. At the same time, AI equips game designers with the capability to analyze game player behavior, and to enhance game content based on this. The process that enables adjusting game difficulty by a player's skills and to deliver personalized content, creating thus a unique game experience for the player. 

## 4.3.1 What are Behavior Trees?
Behaviour trees similar as decision trees and both depends on the nodes. Order of execution is determined by the position of the nodes. This order starts from top to bottom and left to right (left-most). Nodes which can not have nodes underneath them as Leaf Nodes are called Task Nodes. If a task has the Failure or Success statues this will lead to the next node with left to right flow otherwise statue can be "Running". Control of execution by checking the statues of underneath nodes is provided by composites that are the root of execution branches. Selector composite will execute nodes below and considred successful if any nodes return a success otherwise if all nodes return failure it will return failure. Sequence composite will returns successful if every sub node in sequential order is successfull otherwise it will returns failure if one step fails. 
**Combining Multiple Composites: **

![image](https://github.com/user-attachments/assets/961990bc-5124-4d88-b37f-12dff2b3eab3)
**Figure 15:** [[30]](#References)

## 4.4 The Evolution of AI in Games
Early video games, such as Pac-Man (1980) and Space Invaders (1978), had utilized simple AI in generating usually totally predictable patterns that the enemies would make. These were basically the founding of AI in games, whereby the simple algorithms ran enemy movements that the AI responded to, using player inputs in a pattern-based reaction. In Pac-Man, for example, the four ghosts had different movement algorithms, each posing a different kind of challenge to the player. Because of the limitation of hardware at that time, the complexity of AI could only focus on creating challenging but predictable behaviors for enemies.  [[4]](#References)

![](https://upload.wikimedia.org/wikipedia/en/5/59/Pac-man.png)

**Figure 1:** Pac-Man Gameplay [[5]](#References)

The 1990s began with the release of Civilization in 1991 and Starcraft: Brood War in 1998, both milestones in the development of AI within video games; each had different strategies and ways to approach game play. Civilization is a Turn-Based Strategy where the AI acts through scripted patterns but adjusts itself to the player's empire, reacting to military and tactical changes. On the other hand, Starcraft is a Real-Time Strategy game where the focus is on rapid decision-making and unit management, with the AI adjusting its tactics based on player actions but not learning or evolving through gameplay. [[6]](#References)

![](https://assets.2k.com/1a6ngf98576c/1UqxC4UCbM4iM0fl0EOqKh/7f03ee64737fb071199814fdd8753010/civ-1_screen9.png)

**Figure 2:** Civilization game board [[7]](#References)

![](https://upload.wikimedia.org/wikipedia/en/thumb/2/24/Valkyrie_squadron_%28StarCraft%29.png/220px-Valkyrie_squadron_%28StarCraft%29.png)

**Figure 3:** Starcraft: Brood War [[8]](#References)

In the 2000s, Forza Motorsport and World of Warcraft furthered the development of game AI in 2005 by using the same approach: behavior predefined. Forza's bots follow defined paths, and once hit, they will fix their trajectories. This is still not an example of adaptive behavior. In World of Warcraft, boss AI follows specific patterns and timers: reacting to the players but without learning or adapting for optimization of strategies. These games demonstrate scripted AI programmed to deliver challenging yet predictable experiences. [[4]](#References)

More recently, reinforcement learning has been used to inject some dynamism into the way AI works in games, including recent titles like Red Dead Redemption 2 (2018) and Halo Infinite (2021). In the case of Red Dead Redemption 2, NPCs use RL in order to have their behavior evolve due to players' actions, offering a very realistic ever-changing world. Similarly, AI enemies in Halo Infinite learn from combat interactions and change their strategies to make the experience even more unpredictable and challenging. These games really drive home the point of how much RL is influencing the mold of adaptability and realism in modern gaming AI. 

 

![](https://shared.cloudflare.steamstatic.com/store_item_assets/steam/apps/1174180/ss_bac60bacbf5da8945103648c08d27d5e202444ca.600x338.jpg?t=1720558643)

**Figure 5:** Red Dead Redemption 2 [[9]](#References)

![](https://miro.medium.com/v2/resize:fit:720/format:webp/0*DMvjExZPJG93do86.jpg)

**Figure 6:** World of Warcraft [[4]](#References)

![](https://shared.cloudflare.steamstatic.com/store_item_assets/steam/apps/1240440/ss_37ff572078ca25e21d1d2a49c9bf5cb21fcc0200.600x338.jpg?t=1730830074)

**Figure 7:** Halo Infinite [[10]](#References)

The evolution of artificial intelligence in games has progressed significantly alongside advancements in technology and game design. In the past, AI was primarily limited to simple commands and scripted behaviors, which resulted in predictable and static interactions within the game. Early AI systems could only execute basic tasks, such as following predefined paths and providing limited responses to player actions. These systems lacked the ability to adapt or offer dynamic gameplay experience. However, with the development of more sophisticated algorithms and increased computational power, AI in games has become much more complex. Today, AI can learn from player behavior, adapt to different situations, and provide a more immersive, dynamic, and personalized gaming experience.

## 4.4 What Will We Use?
In our game, we decided to use Behavior Trees. That is why, over some period of time, the AI will continue developing depending on how the player acts, chooses, or generally develops his or her game. Precisely, that could be most applicable for the King of Gladiators, the final boss. For instance, the King of the Gladiators might initially be way stronger than the player; as the player advances and becomes strong, the AI evolves through observing what moves the player makes and thus adjusts his strategy inductively. Integration of reinforcement learning into our game: The AI will evolve with each progressing stage by the player because, as the player proceeds and wins levels, so will the King of Gladiators. For example, the AI might start out being 5 times stronger than the player, but in later stages of the game, it will evolve to be stronger and more strategic, matching the advancement of the player. Later stages could range from 10x to 3x multiplier, depending on the actions taken by both the player and the AI. This allows the AI to learn from what moves the player makes and adapt accordingly. 

Dynamic Decision Making: The behavior of the King of the Gladiators will not be fixed; instead, the AI will reassess every fight and encounter in light of previous player actions. The AI strategies will change as the player overcomes different challenges, making each new battle harder and less predictable. This will create a more dynamic experience, much like in games such as Red Dead Redemption 2 and Halo Infinite, where AI adapts and responds to the actions of players. Adaptation for Player Progression: The AI will also learn from the items and resources that the player gains at each stage. As such, while the player gains new weapons or equipment, King of Gladiators learns how to counter the usage of such new tools. This will make every level more personalized and challenging. Finally, reinforcement learning will have AI improve at every stage, making for an opponent who is increasingly hard to play and adapt to. All this will be guaranteed to the players for a challenging realistic and thrilling experience.

# 5. What is a Game Engine
A game engine is a software framework that is utilized for creating video games; it contains necessary components, such as rendering, simulation of physics, processing of audio, artificial intelligence, and management of user interface. These components enable game developers to build interactive and visually appealing gaming experiences. Game engines simplify complex coding processes, which enables faster development. For instance, famous game engines include Unity, Unreal Engine, Godot. They are highly in demand due to their cross-platform abilities and well-functional tools for developing games [[11]](#References)
Game engines typically include these components:
* Rendering System: The rendering system is tasked with rendering the visual information within a game. This system converts the 2D or 3D models into displayable images and takes care of lighting, shading, and textures in producing realistic graphics. 
* Physics Engine: The physics engine emulates the real-world physics that occur in a game, like gravity, collisions, and object interactions. It makes sure objects in the game move and respond to the game world in a natural, realistic way.
* Animation System: The animation system governs character and object movements; it allows the seamless transition between one pose or action and another. It's crucial for implementing realistic character behavior and interaction. 
* Audio System:  Game sounds, such as background music, sound effects, and voices over, are all part of the audio system. It will create a much more immersive audio environment in which the player can re-engage. 
* Artificial Intelligence (AI):  AI allows NPCs to think intelligently and react to events. It comprises various algorithms defining the actions, pathfinding, and decision-making by an NPC. 
* Scripting System:  The scripting system allows developers to program game mechanics and interactions using languages such as C# in Unity or C++/Blueprints in Unreal Engine. 
* UI System: The UI system handles on-screen elements, such as menus, health bars, and scores, which give visual feedback to the player and allow him or her to navigate the game. 
* Networking System: The networking system allows for online multiplayer, taking care of connections, data synchronization, and player interactions across a network.
* Database and Asset Management:Assets of the game, such as textures, models, and sounds, are handled along with the data of the game; it ensures proper loading and arrangement of resources. 
* Shader System:The shader system grants developers the opportunity to achieve particular visual effects  with the help of small programs running on the GPU. 
* Lighting System:  The lighting system provides different types of lighting, such as ambient, directional, and point lights, to create realistic environments with shadows and highlights. 
* Particle System: The particle system models small, dynamic objects like smoke, fire, explosions, or snow, creating visual effects that enhance the atmosphere of your game.
* Navigation System:  The navigation system allows NPCs to move around the game world using pathfinding algorithms that find the most optimal paths around obstacles. 
* Cinematics and Cutscene Tools:  These tools are responsible for developing story sequences or cutscenes that add more narrative depth, where the camera angle and character movements are controlled by the developer. 
* Post-Processing Effects:  It involves the addition of camera effects such as blurring, color grading, and contrast to make the game look more cinematic.
* Input System: This is the management of data from keyboards, mice, controllers, and other devices and mapping them to specific in-game commands.
* Profiling and Optimization Tools: These tools allow developers to analyze game performance, identifying resource-intensive components and improving game efficiency. 
* Asset Pipeline: The asset pipeline allows developers to import content from external sources (like 3D modeling software) into the game engine and manage these resources efficiently. 
* Platform Support: Platform support allows developers to compile and optimize the game for various platforms (PC, consoles, mobile), ensuring it performs well on each. 

Gregory, J. (2014). Game Engine Architecture. A K Peters/CRC Press. 

## 5.1. Popular Game Engines:
![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEieOtZ6EEzVtz1-cqkNDOLfMUXnoyHjHT3ScBHmRDlTB4ZEf15M_yoweBTEMx5qbq5R2XQZe99eg4eQIglgm4CB_KHyCIOUKDl5yzfSBTfx_QGGhmDaDNIu6iSWmNy5ymzcftnHQxYdGVipu7KOkniqKcZ-zNDVZKXoAMtfjvx0Ez3iMshICa54ZVC5/w640-h330/unity-unreal%20engine-cryengine-godot.jpg)
[[29]](#References)
### 5.1.1. Unity
**Description:** This is one of the most accessible and intuitive game engines; it is well-suited for both 2D and 3D game development. It features cross-platform support that can be used to create games on PC, console, mobile, and VR/AR platforms. It is programmable in C#. Unity has a huge asset store and an active community.
**Key Features:**
* Cross-platform support
* Real-time rendering
* Asset store
* Extensive documentation and tutorials
[[12]](#References)

### 5.1.2. Unreal Engine:
**Description:** Unreal Engine by Epic Games is known for its great-looking graphics and complex physics. It supports programming languages like C++, but it also has a visual scripting system called Blueprint. It's utilized in AAA games and projects that demand cinematic quality. 

**Key Features:**
* High-quality visuals and rendering (e.g., Unreal Engine 5 with Nanite and Lumen)
* Blueprint visual scripting
* Advanced physics and AI
* Open-source and free for use with royalty system on commercial games
[[13]](#References)

### 5.1.3. Godot:
**Description:** Godot is a free, open-source game engine that is most powerful for 2D game development but also supports 3D games. Godot uses its own Python-like scripting language called GDScript and supports C#. It is lightweight and fast, hence more popular among indie developers. 

**Key Feature:**
* Open-source and free
* Lightweight and easy to use
* Supports 2D and 3D game development
* GDScript, C#, and visual scripting options
[[14]](#References)

### 5.1.4. CryEngine:
**Description:** CryEngine is a game engine known for its remarkable visuals and visual effects; it is primarily used for open-world and large-scale 3D games. It is written in C++, but languages such as Lua and Python can also be used on top of it. 
**Key Features:**
* Realistic graphics and rendering
* Open-world capabilities
* Built-in AI and physics systems
* Free to use with royalty payments for commercial use
[[15]](#References)

### 5.1.5. Cocos2d:
**Description:** Cocos2d is an open-source game engine widely used for developing mobile games. It is focused on 2D games, but 3D games can also be developed. It is used widely by indie developers, especially those who develop games for Android and iOS.

**Key Features:**
* Free and open source
* Optimized for mobile platforms
* Supports 2D and limited 3D development
* Cross-platform support
[[16]](#References)

### 5.1.6. GameMaker Studio 2:
**Description:**  GameMaker Studio 2 is an impressive game engine but user-friendly for 2D game development. It combines both a visual programming approach and a script-based approach. Ideal for smaller projects and indie game developers. 

**Key Features:**
* Drag-and-drop visual programming
* Built-in scripting language (GameMaker Language)
* Cross-platform export
* Easy learning curve
[[17]](#References)

## 5.2. Why We Chose Unity for Our AI-Based PC Game
While developing a PC-based AI-driven game, Unity is considered an ideal engine that has been chosen for the above-mentioned project based on a few key features and capabilities. Here's why we chose Unity:

### 5.2.1.  Advanced AI Integration
Unity comes with powerful tools and libraries to implement AI in our game. The engine, from pathfinding using NavMesh to decision trees and state machines, supports a variety of AI techniques that will make it quite easy to implement intelligent behaviors for NPCs and enemies. Moreover, Unity's support for the integration of machine learning makes it possible to experiment with different AI models with a view to enhancing gameplay and NPC interactions. 

### 5.2.2. Real-Time Rendering and Graphics
Most AI games have great visuals to make their worlds feel immersive and real. Real-time rendering within Unity enables us to build visually pleasant environments so that the AI behaviors  become part of the visual experience. By leveraging Unity's powerful rendering tools, you can build realistic, dynamic worlds that respond to the events and behaviors of AI in your game. 

### 5.2.3. Cross-Platform Support
Unity has excellent support for cross-platform development, which will be highly helpful in the development of our AI-based PC game and maybe other platforms. We can deploy our game on various operating systems like Windows, macOS, and Linux, and even consider future support for VR/AR platforms from one codebase. This flexibility allows targeting more platforms with a lot less extra work. 

### 5.2.4. Ease of Prototyping and Rapid Development
Unity's drag-and-drop functionality, together with the rich asset store, lets us prototype AI systems fast and test them in a variety of scenarios. This rapid building and iteration capability is crucial to perfecting the complex behaviors of AIs, testing their impact on gameplay, and refining every element of a game. Its visual scripting functions, such as Bolt, also come in very handy with those on the team not so into coding. 

### 5.2.5. Robust Community and Asset Store
Unity's huge and active developer community, along with its Asset Store, opens up access to a huge repository of resources, plugins, and solutions that speed up our work on game development. Specifically, it is easy to build on top of the already created AI-related assets, scripts, and common solutions for some problems, giving us more resources to concentrate on game-specific AI implementations. 

### 5.2.6. Machine Learning and AI Support
Unity's ML-Agents Toolkit makes integrating machine learning models into the game easier. For such an environment, we can start working on some advanced AI features involving reinforcement learning that may be useful for the creation of more clever NPCs or adaptive gameplay systems. This is indispensable for an AI-oriented game in case the gameplay should be done dynamically by some intelligent system. 

### 5.2.7. Scalability for Complex AI Systems
AI in games can quickly become computationally intensive, especially with complex decision-making, pathfinding, and simulations. Unity's performance optimizations and flexible architecture allow us to scale AI systems efficiently, ensuring the game remains performant even with large numbers of NPCs or advanced AI-driven events. 

### 5.2.8. Extensive Documentation and Tutorials
Unity has extensive documentation and a plethora of tutorials that cover everything from basic AI programming to advanced machine learning integration. This will be of great benefit to our team in finding solutions to problems and learning how to implement certain AI systems without having to reinvent the wheel. Unity is the best for our AI-based PC game due to its facilities, flexibility, and support necessary for effectively embedding sophisticated AI systems. Be it machine learning, advanced pathfinding, or even the creation of believable NPC behaviors, Unity has it all to materialize this AI-infused vision without losing one iota of visual quality or smoothness in gameplay. 

# 6. Statistical Analysis of Preferred Game Genres and Tools 

The paper now goes on to the detailed analysis of the game project developed in turn-based strategy, tactical RPG, and roguelike genres. We will analyze the tools applied for the development of the game, player demographic statistics, and favorite features. When referring to a discussion of the popularity of such genres, gameplay mechanics, and player demographics, it comes to how game design shapes player interaction. Of the genres which will be applied to our project, the turn-based strategy genre allows players to make moves one after another, hence having strategic depth, while in the tactical RPG genre, it allows story-based progress and the development of characters. Furthermore, the addition of roguelike elements in a new game ensures that it is different from any other game played, making it unique each time. This blend of genres gives the player an enriching experience where players can easily switch between playstyles and work out new strategies.

## 6.1. Preferred Genre Statistics
### 6.1.1. Turn-based strategy (TBS)
TBS games are those that usually deal with large-scale strategy and planning over a map or scenario, commanding units or factions in order to compete for territory, resources, or objectives against other players or AI. [[18]](#References)

![](https://github.com/user-attachments/assets/6c9d76be-1dfe-4cd3-8185-c820079322b2)

**Figure 8:** Most Played Turn-based Strategy Games (14.11.2024) [[19]](#References)

While some turn-based strategy games have been able to break through the 200,000-player peak milestone, as shown in figure 8, Braveland has attained this great achievement and has been a huge success in the genre. This means that the game was well-received by gamers, was deep enough, had engaging mechanics, and had the potential to keep growing in the turn-based strategy space. Such milestones are a testament to the game's widespread appeal and its place among successful titles in the industry. 

![](https://github.com/user-attachments/assets/0658ed42-bf18-4b11-be3b-21f472eb632d)

**Figure 9:** Steam Turn-based Strategy Game Releases by Month [[20]](#References)

It can be taken from figure 9 that turn-based strategy games are released at an approximate rate of 100 a month. It also captures the uprising growth in the genre and the increasingly growing interest among players to play strategy-oriented games with deep planning and decision-making. The development focuses on providing more depth and variety in this genre by getting players to think tactically and strategically. 

### 6.1.2 Tactical RPG
Tactical RPGs incorporate narrative and characters with strategic acting. Unlike common RPGs, most TRPGs focus on extensive strategy, team management, and tactical-based battles on grid-scaled battlefields. Players have to think over each step in a game, because positioning and terrain usage by characters can make lots of difference during battles. [[21]](#References)

![](https://github.com/user-attachments/assets/d9b2e3f1-cdf4-4d6e-9d8e-ae87da994ab7)

**Figure 10:** Most Played Tactical RPG games (14.11.2024)[[22]](#References)

Braveland not only fits into TBS but also into the tactical RPG genre. The combination of tactical combat, character development, and story-driven gameplay combined to help it achieve over 200,000 peak players. This speaks to how wide of a net is cast for this game in particular, within multiple genres, but it also signals a growing trend for tactical RPGs and their capability for holding onto a very large, engaged player base. 

![](https://github.com/user-attachments/assets/183dc5f0-dc03-44b5-92d6-45c433a96cb5)

**Figure 11:** Steam Tactical RPG Game Releases by Month [[23]](#References)

Figure 11 shows that tactical RPGs are released at an approximate rate of 30 titles a month. This proves that while the genre is picking up, it still is more selective than most. Developers are focused on releasing better content with deep strategies, character progressions, and storytelling. The relatively lower number of releases reflects the fact that such deep storytelling games take their time to make and polish. 

### 6.1.3 Roguelike
The roguelike is a class of role-playing video game that traditionally features a dungeon crawl through procedurally generated levels, turn-based gameplay, grid-based movement, and permanent death of the player character. [[24]](#References)

![](https://github.com/user-attachments/assets/b17e0e0b-f51a-4a93-acfd-4aefdfd81fe0)

**Figure 12:** Most Played Roguelike games (14.11.2024)[[25]](#References)

As illustrated in Figure 12, the rogue-like game Don't Starve Together has reached over 100,000 peak players. That goes to show its mass appeal by marrying survival elements with the unpredictability of roguelike gameplay. Its frequent updates, cooperative features, and tough mechanics have contributed to its success and ensured its status as a big roguelike title. This milestone shows the capability of this game to consistently attract a massive player base. 

## 6.2. Preferred Tools Statistics
### 6.2.1. Unity Statistics
 
![](https://github.com/user-attachments/assets/a159f8fb-4843-4611-9417-3a4deaf95ce6)

**Figure 13:** Unity Usage Statistics [[27]](#References)

Figure 13 shows the high growth of Unity since it was released in the year 2008. It suddenly began to rise and, particularly in game development, became a vital tool in which many developers from around the world plunged by 2023. In 2024, Unity started getting used not only in game development but also for educational purposes, simulations, and architectural visualization. Such sudden growth was the result of its strong features combined with accessible platforms that can work on a number of systems easily. 

### 6.2.2 Visual Studio Statistics

![](https://github.com/user-attachments/assets/b7e4c035-0d19-4180-99bc-a4e13c4d6551)

**Figure 14:** Visual Studio Statistics [[28]](#References)

From figure 14, the market share of Visual Studio stands at 27.6%, indicating that it is among the most widely used IDEs among developers. The "Others" are 72.4%, meaning that a lot of developers still use other IDEs and tools. That means even though Visual Studio is one of the leading choices, the landscape of development tools is so varied, with different tools fitting different needs and preferences. 

# 7. Inspired and Similar Projects
Looking through examples of other, similar works gives valuable insight during refinement and in innovating new concepts within a game. The most immediate inspirations are "Rule and Munus", which relates with turn-based strategies and RPGs: "Loop Hero", "Civilization VI", "Divinity: Original Sin 2", and "Swords and Sandals" did their parts for inspiration with mechanics and in-game events. Each of these games has set standards in town-building, character development, and AI-driven gameplay and thus provided both inspiration and points of contrast for the unique aspects of "Rule and Munus." 

## 7.1. How We Are Different
"Rule and Munus" is unique because it combines the mechanics of a roguelike game with a strong town-building feature. It therefore offers a gameplay loop wherein players will be concerned with combat but also with the strategic growth of their town. Unlike turn-based games, this project puts the emphasis on decision-making with consequences throughout on town resources, character growth, and into subsequent rounds. Again, a dice-roll-based system for combat actions brings that layer of randomness more familiar to the tabletop RPG but is developed in its execution for a digital, replayable game. 

## 7.2. What We Improved and Can Improve
We improved existing models by refining the balance between chance-namely, dice rolls-and strategy. Whereas in "Swords and Sandals," the fights start to get a little repetitive, "Rule and Munus" offers randomized events in town-building that force one to strategize for the long run rather than just preparing for a single encounter. Further development in NPC intelligence and decision-making for adapting challenges is possible. Increasing the number of unique character skill trees and options in resource management may further enhance strategic depth in town-building and combat. 

## 7.3. Inspired Features
Key features inspired by other games include:
**Dice-Roll Combat:** from "Dungeons and Dragons," adding excitement and unpredictability.
**Town-Building and Resource Management:** influenced by "Loop Hero," allowing players to shape their home base, which directly impacts character progression.
**Strategic Depth and Replayability:** inspired by "Civilization VI," encouraging a cycle of growth, conflict, and expansion.
Integrating these elements into "Rule and Munus" allows us to blend familiar mechanics with novel interactions, positioning the game as a fresh take within the turn-based, strategy, and RPG genres.

# 8. Our Project Goals:
The goal of this game is to develop an AI-based strategy RPG. In our game, the AI will be able to adapt and evolve based on the player's in-game behavior. It would analyze the player's strategies and create a far more dynamic and challenging in-game experience. The player will play the role of a gladiator who develops himself and his village. The ultimate goal of the gladiator is to defeat the king, who, through AI, develops and strengthens himself constantly. This process will give more strategic depth to the game and simultaneously provide players with an exciting and challenging experience. The game tries to keep the player in it with its rich storyline, high levels of competitiveness, great visuals, and atmospheric music. 

## 8.1. Market Goals (On Steam Platform):
* Achieve over 85% positive reviews: We aim to offer a high-quality gaming experience that will be well-received by players and gather positive feedback.
* Reach 15,000+ players: We plan to introduce the game to a large player base, building a solid player community on the Steam platform.
* Maintain 100+ concurrent players: The game should have a constant presence of active players, ensuring a dynamic community.
* Offer support for 10 different languages: Our goal is to provide multilingual support to cater to a broader global audience.
* Become a competitive game within its genre: We aim to create a strong competitive environment within AI-based games and achieve a position where we can compete with other games in the same category.
* Build a player community: We aim to create a community where players can share their in-game achievements and experiences. By bringing players together on social media platforms, we will encourage them to share their experiences and successes. This will be crucial for enhancing community interaction and fostering player engagement.

# 9. Conclusion
The evolution of AI and machine learning in game development offers developers various possibilities to create intelligent, dynamic, and immersive gaming experiences. We identified key trends in game design and market preferences that align with our project’s goals, including the appeal of strategy-driven games like turn-based strategies and roguelikes. As we develop the project, our primary objectives are to differentiate our product in a competitive market and deliver a scalable, user-focused experience

# References
[1] https://www.ibm.com/topics/artificial-intelligence

[2] https://www.ibm.com/topics/machine-learning

[3] https://www.engati.com/blog/ai-for-gaming

[4] https://medium.com/@DylanCa_/evolution-of-ai-in-video-games-from-1980-to-today-e3344acaed4c

[5] https://en.wikipedia.org/wiki/Pac-Man

[6] https://medium.com/@DylanCa_/evolution-of-ai-in-video-games-from-1980-to-today-e3344acaed4c

[7] https://civilization.2k.com/civ/

[8] https://en.wikipedia.org/wiki/StarCraft:_Brood_War

[9] https://store.steampowered.com/app/1174180/Red_Dead_Redemption_2/

[10] https://store.steampowered.com/app/1240440/Halo_Infinite/

[11] https://www.taylorfrancis.com/books/mono/10.1201/9781315267845/game-engine-architecture-third-edition-jason-gregory

[12] https://docs.unity.com/

[13] https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-5-documentation

[14] https://docs.godotengine.org/en/stable/index.html

[15] https://www.cryengine.com/docs/static/engines/cryengine-5/categories/23756816

[16] https://docs.cocos2d-x.org/cocos2d-x/v4/en/

[17] https://manual.gamemaker.io/monthly/en/#t=Content.htm

[18] https://agate.id/the-art-of-strategic-gameplay-turn-basedgames/#:~:text=Turn%2Dbased%20strategy%20(TBS),territory%2C%20resources%2C%20or%20objectives

[19] https://steamdb.info/charts/?tagid=1741&sort=peak

[20] https://steamdb.info/stats/releases/?tagid=1741

[21] https://www.europeanstudios.com/encyclopedia/tactical-rpg-video-game-genre/

[22] https://steamdb.info/charts/?tagid=21725


[23] https://steamdb.info/stats/releases/?tagid=21725

[24] https://en.wikipedia.org/wiki/Roguelike

[25] https://steamdb.info/charts/?tagid=1716&sort=peak

[26] https://steamdb.info/stats/releases/?tagid=1716

[27] https://trends.builtwith.com/widgets/Unity

[28] https://distantjob.com/blog/visual-studio-vs-visual-studio-code/

[29] https://recepkarademir.blogspot.com/2022/07/godot-oyun-motoru-hakkinda.html
