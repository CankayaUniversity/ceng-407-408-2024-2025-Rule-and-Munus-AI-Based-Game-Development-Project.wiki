# 1. Abstract
In our research, we aimed to understand and define the integration of artificial intelligence (AI) in game development, focusing on AI techniques, machine learning and reinforcement learning, enhance player experiences and game mechanics. We examine the evolution of AI in gaming, highlighting tools, game genres, and our core features. We discuss selecting Unity as the core game engine due to its advanced AI integration capabilities, cross-platform support, and scalability for complex AI systems. Additionally, we analyze industry statistics on popular game genres and development tools, including turn-based strategy (TBS) games, tactical RPGs, and roguelikes, to support strategic design choices. By evaluating current projects and their features, this review establishes a foundation for our AI-based game development project, detailing our objectives for innovation, market placement, and differentiation in the gaming industry.[[1]]

# 2. Introduction
The game development industry has witnessed a significant evolution in recent years, thanks to artificial intelligence. It is not only enhancing traditional game mechanics but also providing new ways to engage players through adaptive gameplay, procedural content generation, and intelligent NPC (non-player character) behavior. In this review, we aim to explore the role of AI in gaming, focusing on the tools, technologies, and methods available to game developers today.
We begin with an overview of existing AI-driven projects, discussing their goals, technologies, and the common challenges. Another key focus of is to evaluate various game development tools and game engines, comparing popular platforms such as Unity, Unreal Engine, CryEngine, and others, with a particular emphasis on Unity’s AI capabilities. By analyzing statistical data on preferred genres, tools, and design strategies, we gain insights into market trends that guide the development of our project.
This literature review also examines projects that have inspired our approach and highlights features we plan to enhance. At the end, our goal is to contribute to the field of AI in gaming by developing a project that integrates AI capabilities with an accessible, engaging gaming experience for users on platforms like Steam.

# 3. Evaluation of Game Development
Game development has evolved with advancements in design paradigms, tools, and player engagement strategies, catering to diverse genres and mechanics. Current evaluations often focus on balancing technical complexity with player experience, especially in genres like turn-based strategies, roguelikes, and tactical RPGs, where strategic depth and replayability are key. Studies emphasize the impact of iterative development, the integration of AI for dynamic challenges, and user-centric design for lasting engagement.

# 3.1. Aim of Existing Projects
Most game projects today aim to enhance player immersion through interactive storylines and decision-making mechanics. Games like "Loop Hero" focus on town-building and resource management, where progression is integral. Similarly, "Sid Meier's Civilization VI" emphasizes long-term strategy, allowing players to influence entire civilizations. Projects also aim to implement innovative AI that provides unique challenges, as seen in games like "Divinity 2: Original Sin 2," where NPCs and enemies adapt to player actions, enhancing the gameplay experience.

# 3.2 General Information on Tools, Genres, and Features
•	Tools: Popular game engine Unity allow developers to craft complex mechanics and visuals with extensive scripting support, commonly using C# for Unity-based projects.
•	Genres: Turn-based strategy games and tactical RPGs are designed around player decision-making and resource management, often incorporating roguelike elements that add replayability through randomization and permadeath.
•	Features: Key features include AI-driven combat, town-building mechanics, inventory management, and character customization. In "Rule and Munus," town development and strategic combat with dice rolls define player progression, mirroring features from games like "Swords and Sandals" and "Dungeons and Dragons."

# 4.1 What is AI?
Artificial intelligence (AI) is a branch of technology that enables computers and machines to mimic human capabilities, including learning, understanding, problem-solving, decision-making, creativity, and autonomy. [1]
AI not only performs complex tasks but also updates itself through a continuously evolving learning process. Today, it is widely recognized for opening new possibilities, especially in game design, character development, and player behavior analysis.

# 4.2 Machine Learning and Its Working Principle
Machine learning (ML) is a branch of artificial intelligence (AI) and computer science that enables machines to imitate human learning using data and algorithms. ML algorithms consist of three main components: a decision process for pattern recognition, an error function to evaluate prediction accuracy, and a model optimization process that continuously adjusts weights to improve the model's accuracy. The algorithm iteratively updates itself based on training data to make more accurate predictions over time. [[2]]

# 4.2.1 Reinforcement machine learning
Reinforcement machine learning is a machine learning model that is similar to supervised learning, but the algorithm isn’t trained using sample data. This model learns as it goes by using trial and error. A sequence of successful outcomes will be reinforced to develop the best recommendation or policy for a given problem. [2]
Reinforcement learning is commonly used in games to train AI agents to make decisions in dynamic environments. By interacting with the game, the AI learns from the outcomes of its actions—receiving rewards for successful moves and penalties for mistakes. This learning process allows the AI to improve its strategies over time, making it adaptable enough to compete with human players. Reinforcement learning is used in video games, where the AI continuously refines its behavior to achieve optimal performance.

# 4.3 What is AI for gaming?
AI for gaming refers to the integration of artificial intelligence techniques and technologies into video games to create more dynamic, responsive, and immersive gameplay experiences. [[3]]
AI in games aims to provide players with more interactive and realistic experience. AI directs the behavior of in-game characters, providing real-time and meaningful responses to the player's actions. This is evident in features such as enemies becoming smarter and creating more dynamic and natural interactions within the game world. Additionally, AI gives game designers the ability to analyze player behavior and improve game content using this data. This process allows for the adjustment of game difficulty levels based on the player’s skills and the delivery of personalized content, thus creating a unique gaming experience for each player.

# 4.4 The Evolution of AI in Games
Early video games like Pac-Man (1980) and Space Invaders (1978) utilized basic AI that primarily focused on creating predictable patterns for enemies. These games laid the foundation for AI in gaming, using simple algorithms to control enemy movements, where the AI would react to player inputs in a pattern-based fashion. In Pac-Man, for example, the four ghosts had distinct movement algorithms, each presenting a different type of challenge for the player. The complexity of AI at the time was limited due to hardware constraints, focusing mostly on creating challenging yet predictable behaviors for enemies. [[4]]

![](https://upload.wikimedia.org/wikipedia/en/5/59/Pac-man.png)

Figure 1: Pac-Man Gameplay [[5]]

In the 1990s, Civilization (1991) and Starcraft: Brood War (1998) represent milestones in the evolution of AI within video games, showcasing different strategies and approaches to gameplay. Civilization is a Turn-Based Strategy game where the AI follows scripted patterns but adapts to the player’s empire, reacting to military and tactical changes. On the other hand, Starcraft is a Real-Time Strategy game where the focus is on rapid decision-making and unit management, with the AI adjusting its tactics based on player actions but not learning or evolving through gameplay. [[6]]

![](https://assets.2k.com/1a6ngf98576c/1UqxC4UCbM4iM0fl0EOqKh/7f03ee64737fb071199814fdd8753010/civ-1_screen9.png)

Figure 2: Civilization game board [[7]]

![](https://upload.wikimedia.org/wikipedia/en/thumb/2/24/Valkyrie_squadron_%28StarCraft%29.png/220px-Valkyrie_squadron_%28StarCraft%29.png)

Figure 3: Starcraft: Brood War [[8]]

In the 2000s, games like Forza Motorsport (2005) and World of Warcraft (2005) further advanced AI usage in gaming, though still relying on predefined behaviors. In Forza, bots follow scripted paths and fix their trajectories when hit, but their behavior is not truly adaptive. Meanwhile, in World of Warcraft, boss AI follows specific patterns and timers, reacting to players' actions but without learning or adapting to optimize strategies. These games showcase scripted AI designed to create challenging but predictable experiences. [[4]]