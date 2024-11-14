# Rule and Munus Literature Review

# 1. Abstract
In our research, we aimed to understand and define the integration of artificial intelligence (AI) in game development, focusing on AI techniques, machine learning and reinforcement learning, enhance player experiences and game mechanics. We examine the evolution of AI in gaming, highlighting tools, game genres, and our core features. We discuss selecting Unity as the core game engine due to its advanced AI integration capabilities, cross-platform support, and scalability for complex AI systems. Additionally, we analyze industry statistics on popular game genres and development tools, including turn-based strategy (TBS) games, tactical RPGs, and roguelikes, to support strategic design choices. By evaluating current projects and their features, this review establishes a foundation for our AI-based game development project, detailing our objectives for innovation, market placement, and differentiation in the gaming industry.[[1]](#References)

# 2. Introduction
The game development industry has witnessed a significant evolution in recent years, thanks to artificial intelligence. It is not only enhancing traditional game mechanics but also providing new ways to engage players through adaptive gameplay, procedural content generation, and intelligent NPC (non-player character) behavior. In this review, we aim to explore the role of AI in gaming, focusing on the tools, technologies, and methods available to game developers today.
We begin with an overview of existing AI-driven projects, discussing their goals, technologies, and the common challenges. Another key focus of is to evaluate various game development tools and game engines, comparing popular platforms such as Unity, Unreal Engine, CryEngine, and others, with a particular emphasis on Unity’s AI capabilities. By analyzing statistical data on preferred genres, tools, and design strategies, we gain insights into market trends that guide the development of our project.
This literature review also examines projects that have inspired our approach and highlights features we plan to enhance. At the end, our goal is to contribute to the field of AI in gaming by developing a project that integrates AI capabilities with an accessible, engaging gaming experience for users on platforms like Steam.

# 3. Evaluation of Game Development
Game development has evolved with advancements in design paradigms, tools, and player engagement strategies, catering to diverse genres and mechanics. Current evaluations often focus on balancing technical complexity with player experience, especially in genres like turn-based strategies, roguelikes, and tactical RPGs, where strategic depth and replayability are key. Studies emphasize the impact of iterative development, the integration of AI for dynamic challenges, and user-centric design for lasting engagement.

## 3.1. Aim of Existing Projects
Most game projects today aim to enhance player immersion through interactive storylines and decision-making mechanics. Games like "Loop Hero" focus on town-building and resource management, where progression is integral. Similarly, "Sid Meier's Civilization VI" emphasizes long-term strategy, allowing players to influence entire civilizations. Projects also aim to implement innovative AI that provides unique challenges, as seen in games like "Divinity 2: Original Sin 2," where NPCs and enemies adapt to player actions, enhancing the gameplay experience.

## 3.2 General Information on Tools, Genres, and Features
* **Tools:** Popular game engine Unity allow developers to craft complex mechanics and visuals with extensive scripting support, commonly using C# for Unity-based projects.
* **Genres:** Turn-based strategy games and tactical RPGs are designed around player decision-making and resource management, often incorporating roguelike elements that add replayability through randomization and permadeath.
* **Features:** Key features include AI-driven combat, town-building mechanics, inventory management, and character customization. In "Rule and Munus," town development and strategic combat with dice rolls define player progression, mirroring features from games like "Swords and Sandals" and "Dungeons and Dragons."

# AI in Game Development
## 4.1 What is AI?
Artificial intelligence (AI) is a branch of technology that enables computers and machines to mimic human capabilities, including learning, understanding, problem-solving, decision-making, creativity, and autonomy. [[1]](#References)
AI not only performs complex tasks but also updates itself through a continuously evolving learning process. Today, it is widely recognized for opening new possibilities, especially in game design, character development, and player behavior analysis.

## 4.2 Machine Learning and Its Working Principle
Machine learning (ML) is a branch of artificial intelligence (AI) and computer science that enables machines to imitate human learning using data and algorithms. ML algorithms consist of three main components: a decision process for pattern recognition, an error function to evaluate prediction accuracy, and a model optimization process that continuously adjusts weights to improve the model's accuracy. The algorithm iteratively updates itself based on training data to make more accurate predictions over time. [[2]](#References)

### 4.2.1 Reinforcement machine learning
Reinforcement machine learning is a machine learning model that is similar to supervised learning, but the algorithm isn’t trained using sample data. This model learns as it goes by using trial and error. A sequence of successful outcomes will be reinforced to develop the best recommendation or policy for a given problem. [[2]](#References)
Reinforcement learning is commonly used in games to train AI agents to make decisions in dynamic environments. By interacting with the game, the AI learns from the outcomes of its actions—receiving rewards for successful moves and penalties for mistakes. This learning process allows the AI to improve its strategies over time, making it adaptable enough to compete with human players. Reinforcement learning is used in video games, where the AI continuously refines its behavior to achieve optimal performance.

## 4.3 What is AI for gaming?
AI for gaming refers to the integration of artificial intelligence techniques and technologies into video games to create more dynamic, responsive, and immersive gameplay experiences. [[3]](#References)
AI in games aims to provide players with more interactive and realistic experience. AI directs the behavior of in-game characters, providing real-time and meaningful responses to the player's actions. This is evident in features such as enemies becoming smarter and creating more dynamic and natural interactions within the game world. Additionally, AI gives game designers the ability to analyze player behavior and improve game content using this data. This process allows for the adjustment of game difficulty levels based on the player’s skills and the delivery of personalized content, thus creating a unique gaming experience for each player.

## 4.4 The Evolution of AI in Games
Early video games like Pac-Man (1980) and Space Invaders (1978) utilized basic AI that primarily focused on creating predictable patterns for enemies. These games laid the foundation for AI in gaming, using simple algorithms to control enemy movements, where the AI would react to player inputs in a pattern-based fashion. In Pac-Man, for example, the four ghosts had distinct movement algorithms, each presenting a different type of challenge for the player. The complexity of AI at the time was limited due to hardware constraints, focusing mostly on creating challenging yet predictable behaviors for enemies. [[4]](#References)

![](https://upload.wikimedia.org/wikipedia/en/5/59/Pac-man.png)

**Figure 1:** Pac-Man Gameplay [[5]](#References)

In the 1990s, Civilization (1991) and Starcraft: Brood War (1998) represent milestones in the evolution of AI within video games, showcasing different strategies and approaches to gameplay. Civilization is a Turn-Based Strategy game where the AI follows scripted patterns but adapts to the player’s empire, reacting to military and tactical changes. On the other hand, Starcraft is a Real-Time Strategy game where the focus is on rapid decision-making and unit management, with the AI adjusting its tactics based on player actions but not learning or evolving through gameplay. [[6]](#References)

![](https://assets.2k.com/1a6ngf98576c/1UqxC4UCbM4iM0fl0EOqKh/7f03ee64737fb071199814fdd8753010/civ-1_screen9.png)

**Figure 2:** Civilization game board [[7]](#References)

![](https://upload.wikimedia.org/wikipedia/en/thumb/2/24/Valkyrie_squadron_%28StarCraft%29.png/220px-Valkyrie_squadron_%28StarCraft%29.png)

**Figure 3:** Starcraft: Brood War [[8]](#References)

In the 2000s, games like Forza Motorsport (2005) and World of Warcraft (2005) further advanced AI usage in gaming, though still relying on predefined behaviors. In Forza, bots follow scripted paths and fix their trajectories when hit, but their behavior is not truly adaptive. Meanwhile, in World of Warcraft, boss AI follows specific patterns and timers, reacting to players' actions but without learning or adapting to optimize strategies. These games showcase scripted AI designed to create challenging but predictable experiences. [[4]](#References)

In recent years, games like Red Dead Redemption 2 (2018) and Halo Infinite (2021) have integrated reinforcement learning (RL) to create more dynamic and responsive AI. In Red Dead Redemption 2, NPCs use RL techniques to adapt their behavior based on player actions, providing a more lifelike, evolving world. Similarly, in Halo Infinite, AI enemies can learn from combat interactions and adjust their strategies, accordingly, making for a more unpredictable and challenging experience. These games highlight the growing influence of RL in shaping AI's adaptability and realism in modern gaming.

![](https://shared.cloudflare.steamstatic.com/store_item_assets/steam/apps/1174180/ss_bac60bacbf5da8945103648c08d27d5e202444ca.600x338.jpg?t=1720558643)

**Figure 5:** Red Dead Redemption 2 [[9]](#References)

![](https://miro.medium.com/v2/resize:fit:720/format:webp/0*DMvjExZPJG93do86.jpg)

**Figure 6:** World of Warcraft [[4]](#References)

![](https://shared.cloudflare.steamstatic.com/store_item_assets/steam/apps/1240440/ss_37ff572078ca25e21d1d2a49c9bf5cb21fcc0200.600x338.jpg?t=1730830074)

**Figure 7:** Halo Infinite [[10]](#References)

The evolution of artificial intelligence in games has progressed significantly alongside advancements in technology and game design. In the past, AI was primarily limited to simple commands and scripted behaviors, which resulted in predictable and static interactions within the game. Early AI systems could only execute basic tasks, such as following predefined paths and providing limited responses to player actions. These systems lacked the ability to adapt or offer dynamic gameplay experience. However, with the development of more sophisticated algorithms and increased computational power, AI in games has become much more complex. Today, AI can learn from player behavior, adapt to different situations, and provide a more immersive, dynamic, and personalized gaming experience.

## 4.4 What Will We Use?
In our game, we plan to use reinforcement learning (RL) techniques for AI. This approach allows the AI to evolve over time based on the player's actions and strategies. Specifically, this method is highly suitable for the King of the Gladiators, the final boss. Initially, the King of the Gladiators may be much stronger than the player, but as the player progresses and becomes stronger, the AI will evolve by observing the player’s actions and adjust its strategy accordingly.
The integration of reinforcement learning in our game will work as follows:
AI Evolution: As the player progresses through stages, the King of the Gladiators will also grow stronger. For example, the AI might start out being 5 times stronger than the player, but as the player advances to later stages, the AI’s strength and strategy will evolve to match the player's progress. In later stages, this multiplier could range from 10x to 3x, depending on the actions taken by both the player and the AI. This allows the AI to learn from the player’s actions and adjust accordingly.

Dynamic Decision Making: The King of the Gladiators' behavior will not be fixed. Instead, the AI will re-evaluate each fight and encounter based on the player’s previous actions. The strategies of the AI will change as the player faces different challenges, making each new battle more difficult and unpredictable. This will create a dynamic experience similar to games like Red Dead Redemption 2 and Halo Infinite, where AI adapts and responds to player actions.
Adapting to Player Progression: The AI will also learn from the items and resources the player gains in each stage. For example, as the player acquires new weapons or equipment, the King of the Gladiators will learn how to counter these new tools. This will make each stage increasingly personalized and challenging.
In conclusion, reinforcement learning will make AI evolve at each stage, creating an increasingly tough and adaptable opponent. This will ensure a more challenging, realistic, and exciting experience for players.

# 5. What is a Game Engine
A game engine is a software framework used for developing video games, providing essential components like graphics rendering, physics simulation, audio processing, artificial intelligence, and user interface management. These components allow game developers to create interactive and visually engaging gaming experiences. Game engines simplify complex coding processes, enabling a faster development workflow. For example, popular game engines like Unity, Unreal Engine, Godot are widely preferred in game creation due to their cross-platform support and powerful tools
[[11]](#References)
Game engines typically include these components:
* Rendering System: The rendering system is responsible for creating and displaying the game's visuals. It transforms 2D or 3D models into images that can be displayed on the screen, handling lighting, shading, and textures to produce realistic visuals.
* Physics Engine: The physics engine simulates real-world physics within the game, including gravity, collisions, and object interactions. It ensures that objects move and react in a realistic way when interacting with the game world.
* Animation System: The animation system controls character and object movements, allowing for smooth transitions between different poses or actions. It is essential for creating lifelike character behaviors and interactions.
* Audio System: The audio system processes in-game sounds, including background music, sound effects, and voice-overs. It creates an immersive audio environment that enhances the player experience.
* Artificial Intelligence (AI): AI enables non-player characters (NPCs) to behave in intelligent and responsive ways. It includes algorithms that dictate NPC actions, pathfinding, and decision-making.
* Scripting System: The scripting system enables developers to program game mechanics and interactions, using languages like C# in Unity or C++/Blueprints in Unreal Engine.
* UI System: The UI system manages on-screen elements like menus, health bars, and scores, providing players with visual feedback and game navigation options.
* Networking System: The networking system enables online multiplayer functionality, handling connections, data synchronization, and player interactions over a network.
* Database and Asset Management: This system manages game assets (e.g., textures, models, sounds) and game data, ensuring efficient loading and organization of resources.
* Shader System: The shader system allows developers to create visual effects, such as water reflections, surface gloss, and shading, by writing small programs that run on the GPU.
* Lighting System: The lighting system provides different types of lighting (e.g., ambient, directional, and point lights) to create realistic environments with shadows and highlights.
* Particle System: The particle system simulates small, dynamic objects like smoke, fire, explosions, or snow, creating visual effects that enhance the game's atmosphere.
* Navigation System: The navigation system uses path-finding algorithms to enable NPCs to navigate the game world, finding optimal paths around obstacles.
* Cinematics and Cutscene Tools: These tools allow developers to create story sequences or cutscenes that add narrative depth, controlling camera angles and character movements.
* Post-Processing Effects: Post-processing adds camera effects like blurring, color grading, and contrast adjustments to give the game a cinematic look.
* Input System: The input system manages data from devices like keyboards, mice, and controllers, mapping actions to game commands.
* Profiling and Optimization Tools: These tools allow developers to analyze game performance, identifying resource-intensive components and improving game efficiency.
* Asset Pipeline: The asset pipeline allows developers to import content from external sources (like 3D modeling software) into the game engine and manage these resources efficiently.
* Platform Support: Platform support allows developers to compile and optimize the game for various platforms (PC, consoles, mobile), ensuring it performs well on each.  

Gregory, J. (2014). Game Engine Architecture. A K Peters/CRC Press.

## 5.1. Popular Game Engines:
![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEieOtZ6EEzVtz1-cqkNDOLfMUXnoyHjHT3ScBHmRDlTB4ZEf15M_yoweBTEMx5qbq5R2XQZe99eg4eQIglgm4CB_KHyCIOUKDl5yzfSBTfx_QGGhmDaDNIu6iSWmNy5ymzcftnHQxYdGVipu7KOkniqKcZ-zNDVZKXoAMtfjvx0Ez3iMshICa54ZVC5/w640-h330/unity-unreal%20engine-cryengine-godot.jpg)
[[29]](#References)
### 5.1.1. Unity
**Description:** Unity is one of the most popular and user-friendly game engines, especially for 2D and 3D game development. With cross-platform support, it allows developers to build games for PC, consoles, mobile devices, and VR/AR platforms. Unity is programmable in C# and offers a vast asset store and strong community support.
**Key Features:**
* Cross-platform support
* Real-time rendering
* Asset store
* Extensive documentation and tutorials
[[12]](#References)

### 5.1.2. Unreal Engine:
**Description:** Developed by Epic Games, Unreal Engine is known for its high-quality graphics and advanced physics simulations. It can be programmed in C++ and also offers a visual scripting system called Blueprint. It is commonly used for AAA games and cinematic-quality projects.

**Key Features:**
* High-quality visuals and rendering (e.g., Unreal Engine 5 with Nanite and Lumen)
* Blueprint visual scripting
* Advanced physics and AI
* Open-source and free for use with royalty system on commercial games
[[13]](#References)

### 5.1.3. Godot:
**Description:** Godot is an open-source game engine, particularly powerful for 2D game development, though it also supports 3D games. It uses GDScript, a Python-like scripting language, and also supports C#. It is lightweight and fast, making it especially popular among indie developers.

**Key Feature:**
* Open-source and free
* Lightweight and easy to use
* Supports 2D and 3D game development
* GDScript, C#, and visual scripting options
[[14]](#References)

### 5.1.4. CryEngine:
**Description:** CryEngine is a game engine known for its high-quality graphics and visual effects, particularly used for open-world and large-scale 3D games. It is developed in C++, but it can also be used with languages like Lua and Python.

**Key Features:**
* Realistic graphics and rendering
* Open-world capabilities
* Built-in AI and physics systems
* Free to use with royalty payments for commercial use
[[15]](#References)

### 5.1.5. Cocos2d:
**Description:** Cocos2d is an open-source game engine typically used for mobile game development. It focuses on 2D games, but 3D games can also be made. It is popular among independent developers, particularly those building games for Android and iOS.

**Key Features:**
* Free and open source
* Optimized for mobile platforms
* Supports 2D and limited 3D development
* Cross-platform support
[[16]](#References)

### 5.1.6. GameMaker Studio 2:
**Description:** GameMaker Studio 2 is a powerful game engine with a user-friendly interface that allows for 2D game development. It combines visual programming and script-based approaches. It is ideal for smaller projects and indie game developers.

**Key Features:**
* Drag-and-drop visual programming
* Built-in scripting language (GameMaker Language)
* Cross-platform export
* Easy learning curve
[[17]](#References)

## 5.2. Why We Chose Unity for Our AI-Based PC Game
As developers working on an AI-based PC game, Unity is the ideal engine for our project due to several key features and capabilities that align perfectly with our requirements. Here's why we chose Unity:

### 5.2.1.  Advanced AI Integration
Unity provides powerful tools and libraries for integrating AI into our game. The engine supports various AI techniques, from pathfinding (using NavMesh) to decision trees and state machines, making it easy to implement intelligent behaviors for NPCs and enemies. Additionally, Unity's support for machine learning integration (using ML-Agents, for example) enables us to experiment with AI models to enhance gameplay and NPC interactions.

### 5.2.2. Real-Time Rendering and Graphics
AI-based games often rely on high-quality visuals to create immersive and believable worlds. Unity's real-time rendering capabilities allow us to create visually appealing environments, helping AI behaviors, such as NPC actions or world changes, to be seamlessly integrated into the visual experience. With Unity's powerful rendering tools, we can create realistic, dynamic worlds that react to the AI-driven events and behaviors in the game.

### 5.2.3. Cross-Platform Support
As we aim to develop our AI-based PC game and potentially expand to other platforms, Unity's cross-platform support is a significant advantage. We can deploy our game on various operating systems (Windows, macOS, Linux) and consider future support for VR/AR platforms, all from a single codebase. This flexibility ensures that we can reach a broader audience with minimal additional effort.

### 5.2.4. Ease of Prototyping and Rapid Development
Unity's drag-and-drop features, coupled with a rich asset store, allow us to quickly prototype AI systems and test them in different scenarios. The ability to rapidly develop and iterate is crucial for refining complex AI behaviors and testing their impact on gameplay. Unity’s visual scripting tools, such as Bolt, are also useful for those on the team who are not heavily focused on coding.

### 5.2.5. Robust Community and Asset Store
Unity’s large and active developer community, as well as its expansive Asset Store, offer access to a wealth of resources, plugins, and solutions that can accelerate our game development. We can leverage existing AI-related assets and scripts or find solutions to common challenges, allowing us to focus more on game-specific AI implementations.

### 5.2.6. Machine Learning and AI Support
Unity’s ML-Agents Toolkit provides a framework for integrating machine learning models into the game. This allows us to experiment with more advanced AI features like reinforcement learning, which could be beneficial for creating smarter NPCs or adaptive gameplay systems. This flexibility is essential for an AI-focused game where we want the gameplay experience to evolve based on intelligent systems.

### 5.2.7. Scalability for Complex AI Systems
AI in games can quickly become computationally intensive, especially with complex decision-making, pathfinding, and simulations. Unity's performance optimizations and flexible architecture allow us to scale AI systems efficiently, ensuring the game remains performant even with large numbers of NPCs or advanced AI-driven events.

### 5.2.8. Extensive Documentation and Tutorials
Unity offers comprehensive documentation and a vast array of tutorials that cover everything from basic AI programming to advanced machine learning integration. This makes it easier for our team to find solutions to problems and learn how to implement specific AI systems without needing to reinvent the wheel.
In conclusion, Unity is the ideal game engine for our AI-based PC game because it provides the necessary tools, flexibility, and support to integrate sophisticated AI systems effectively. Whether it's leveraging machine learning, advanced pathfinding, or creating realistic NPC behaviors, Unity offers everything we need to bring our AI-driven vision to life while ensuring high-quality visuals and a smooth gameplay experience.

# 6. Statistical Analysis of Preferred Game Genres and Tools 

In this section, we provide a detailed analysis of the game project we developed in the genres of turn-based strategy, tactical RPG, and roguelike. We will examine the tools used in the development of the game, player demographic statistics, and preferred features. By discussing the popularity of these genres, gameplay mechanics, and player demographics, we explore how game design influences player interaction.
For the genres used in our project, the turn-based strategy genre allows players to make moves sequentially, creating strategic depth; the tactical RPG genre offers story-based progression and character development opportunities. Additionally, the inclusion of roguelike elements makes each new game experience unique, presenting players with a fresh challenge every time. The combination of these genres provides a rich gaming experience, enabling players to switch between different playstyles and develop new strategies.

## 6.1. Preferred Genre Statistics
### 6.1.1. Turn-based strategy (TBS)
TBS are games that focus on strategic planning and resource management over a large-scale map or scenario. Players have to control units or factions and compete with other players or AI for territory, resources, or objectives. [[18]](#References)

![](https://github.com/user-attachments/assets/6c9d76be-1dfe-4cd3-8185-c820079322b2)

**Figure 8:** Most Played Turn-based Strategy Games (14.11.2024) [[19]](#References)

As shown in the figure 8, some turn-based strategy games have exceeded the 200,000-player peak milestone. Braveland, for example, achieved this significant accomplishment, marking a major success in the genre. This indicates that the game resonated strongly with players, showcasing its depth, engaging mechanics, and the potential for continued growth in the turn-based strategy space. Such milestones are a testament to the game’s widespread appeal and its place among successful titles in the industry.

![](https://github.com/user-attachments/assets/0658ed42-bf18-4b11-be3b-21f472eb632d)

**Figure 9:** Steam Turn-based Strategy Game Releases by Month [[20]](#References)

As seen in figure 9, turn-based strategy games are released at a rate of approximately 100 per month. This shows the genre’s rapid growth and the increasing interest from players in strategy-focused experiences that require careful planning and decision-making. Developers are focusing on offering more depth and variety within this genre, encouraging players to engage in tactical thinking and strategic planning.

### 6.1.2 Tactical RPG
Tactical RPGs (TRPGs) are a sub-genre of RPGs that blend narrative and character development with strategic decision-making. Unlike traditional RPGs, TRPGs emphasize strategic planning, team management, and tactical combat on grid-based battlefields. Players must carefully consider each move, as character positioning and terrain usage can greatly influence the outcome of battles. [[21]](#References)

![](https://github.com/user-attachments/assets/d9b2e3f1-cdf4-4d6e-9d8e-ae87da994ab7)

**Figure 10:** Most Played Tactical RPG games (14.11.2024)[[22]](#References)

As seen in figure 10, Braveland not only falls under turn-based strategy (TBS) but also fits into the tactical RPG genre. This blend of tactical combat, character development, and story-driven gameplay contributed to its success in surpassing 200,000 peak players. This achievement reflects the game's broad appeal across multiple genres, highlighting the increasing popularity of tactical RPGs and their ability to engage a large, dedicated player base.

![](https://github.com/user-attachments/assets/183dc5f0-dc03-44b5-92d6-45c433a96cb5)

**Figure 11:** Steam Tactical RPG Game Releases by Month [[23]](#References)

As seen in figure 11, tactical RPG games are released at a rate of approximately 30 per month. This indicates that while the genre is growing in popularity, it remains more selective compared to other genres. Developers are focusing on delivering high-quality content, with intricate strategy, character progression, and narrative depth. The relatively lower release rate reflects the time and effort needed to create these complex, story-driven games that offer a rich experience for players.

### 6.1.3 Roguelike
Roguelike is a style of role-playing game traditionally characterized by a dungeon crawl through procedurally generated levels, turn-based gameplay, grid-based movement, and permanent death of the player character. [[24]](#References)

![](https://github.com/user-attachments/assets/b17e0e0b-f51a-4a93-acfd-4aefdfd81fe0)

**Figure 12:** Most Played Roguelike games (14.11.2024)[[25]](#References)

As seen in figure 12, Don't Starve Together, a popular rogue-like game, has surpassed 100,000 peak players. This achievement demonstrates the game’s wide appeal, combining survival elements with the unpredictability of roguelike gameplay. Its frequent updates, cooperative features, and challenging mechanics have contributed to its success, making it a significant title in the roguelike genre. This milestone highlights the game's ability to engage a large player base over time.

## 6.2. Preferred Tools Statistics
### 6.2.1. Unity Statistics
 
![](https://github.com/user-attachments/assets/a159f8fb-4843-4611-9417-3a4deaf95ce6)

**Figure 13:** Unity Usage Statistics [[27]](#References)

Figure 13 shows that Unity’s usage has significantly increased since its release in 2008. It quickly gained popularity, especially in game development, and by 2023, it had become a go-to platform for developers worldwide. By 2024, Unity's adoption spread beyond gaming, becoming a key tool in education, simulations, and architectural visualization. This growth is attributed to Unity's powerful features and accessible platforms, making it a versatile tool across various industries.

### 6.2.2 Visual Studio Statistics

![](https://github.com/user-attachments/assets/b7e4c035-0d19-4180-99bc-a4e13c4d6551)

**Figure 14:** Visual Studio Statistics [[28]](#References)

As seen in figure 14, Visual Studio holds a 27.6% share of the developer tools market, reflecting its popularity among developers. However, the "Others" category accounts for 72.4%, showing that many developers still prefer other IDEs and tools. This suggests that while Visual Studio remains a dominant choice, the development tool landscape is diverse, with various options catering to different needs and preferences.

# 7. Inspired and Similar Projects
In game development, referencing and analyzing similar projects provides essential insights for refinement and innovation. "Rule and Munus" can be compared to turn-based strategy games and RPGs like "Loop Hero," "Civilization VI," "Divinity: Original Sin 2," and "Swords and Sandals," all of which have influenced its gameplay and mechanics. Each of these games has set standards in town-building, character progression, and AI-driven gameplay, offering both inspiration and points of contrast for the unique aspects of "Rule and Munus."

## 7.1. How We Are Different
"Rule and Munus" differentiates itself by blending roguelike mechanics with a robust town-building component, creating a gameplay loop where players not only focus on combat but also on the strategic growth of their town. Unlike traditional turn-based games, this project emphasizes decision-making with consequences that affect town resources, individual character growth, and subsequent rounds. Additionally, integrating a dice-roll system for combat actions provides a layer of unpredictability, reminiscent of tabletop RPGs, but tailored for a digital, replayable experience.

## 7.2. What We Improved and Can Improve
We improved existing models by refining the balance between chance (dice rolls) and strategy. Unlike "Swords and Sandals," where combat can become repetitive, “Rule and Munus” introduces randomized events that affect town-building, encouraging players to think beyond individual encounters and plan long-term. There is potential to further enhance NPC intelligence and decision-making, allowing for more adaptive challenges. Adding more unique character skill trees and options for resource management could further deepen the strategic elements of town-building and combat.

## 7.3. Inspired Features
Key features inspired by other games include:
**Dice-Roll Combat:** from "Dungeons and Dragons," adding excitement and unpredictability.
**Town-Building and Resource Management:** influenced by "Loop Hero," allowing players to shape their home base, which directly impacts character progression.
**Strategic Depth and Replayability:** inspired by "Civilization VI," encouraging a cycle of growth, conflict, and expansion.
Integrating these elements into "Rule and Munus" allows us to blend familiar mechanics with novel interactions, positioning the game as a fresh take within the turn-based, strategy, and RPG genres.

# 8. Our Project Goals:
The goal of this game is to develop an AI-based strategy role-playing game (RPG). In our game, the AI will be capable of adapting and evolving based on the player’s in-game behavior. This feature will analyze the player's strategies and create a more dynamic and challenging experience within the game world.
The player, acting as a gladiator, must develop both themselves and their village. The ultimate goal of the gladiator is to defeat the king, who continually develops and strengthens himself using AI. This process will enhance the strategic depth of the game while offering players an exciting and challenging experience.
The game aims to engage the player continuously with its rich story, high levels of competition, impressive visuals, and atmospheric music.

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
