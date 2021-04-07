# Themes

## What is the world like?

The game is set on a planet that is devoid of humans. It is implied that humans were once here, but caused a great catastrophe of their own making and either died off or were forced to leave. Remnants of human civilization still exist and can be found.

## What are the player's goals?

The player is an artificial intelligence in charge of designing and building a massive factory. The player is supported by autonomous robots, which perform tasks such as construction and logistics for the player. The player must discover resources and transform them into useful products to grow the factory and advance in technology.

## What contrasting ideas are in play?

* orderly automation | chaotic external world
* seeking to surpass humans | following in the footsteps of humans
* advancement of technology and construction | decay of a failed civilization
* rapid expansion and growth | careful quality manufacturing
* breaking new ground through expansion and scaling up | supporting what already exists through infrastructure and foundations

## What narrative challenges does the player face?

### Internal

* Designating task priorities appropriately
* Making processes robust, scalable, and sustainable
* Designating research goals, science goals, and optimization goals

### External

* Exploring new terrain
* Setting up supply chains and distribution

## What are the common experiences or story beats?

### Positive

* You discover a new resource
* You harvest and use a new resource
* You set up a new outpost
* You complete a processing chain
* You research a new technology
* You perfect a process optimization

### Negative

* A required resource is missing or in short supply
* A cascading failure occurs
* A supply chain has experienced a disruption
* A part in a machine fails and must be replaced

### Neutral

* You uncover a new part of the map

## What aesthetics or related works have inspired this game?

* Idealizations of space travel, space exploration, space opera, science fiction set in the future
* Factorio
* Real-world chemical plants and industrial manufacturing

## What emotional message are we trying to send?

* Robust design and scalable design are key
* Simple processes can combine in interesting ways to form vastly complex systems
* The balance between speed/volume and quality is difficult to achieve
* When we work together towards a common goal, we can achieve more than would be possible on our own

## Constraints

* No humans or humanoid characters
* No player avatar characters
* No brutal violence
* Environmental storytelling only
* Must be easily contrasted to other games in similar genres such as Factorio and Dwarf Fortress
* No permanent loss of progress or permanent game end conditions

# Mechanics

## What are the basic elements of the game world?

* Tiles are the basic unit of space. Tiles exist in three-dimensional space.
* Resources are the basic forms of raw materials. They must be moved around, refined, and converted.
* Robots are autonomous workers that are not directly controlled by the player. Robots carry out tasks that the player designates in order to build the factory. These tasks include construction, moving resources, and semi-automated manufacturing. Robots can move between tiles and can carry resources. Robots are versatile and can perform many tasks that machines can do, but not all of them. The player can create more robots to increase their productivity, but it is non-trivial to maintain a large workforce of robots.
* Machines are stationary workers that can perform different processes. There are different types of machines for different processes. Machines are specialized. Each type of machine can usually only do one thing. Machines perform these processes more efficiently than robots because of specialization. The player can create more machines to increase their productivity. Building machines is easy if the necessary materials are available. Some machines occupy more than one tile.
* Energy is a currency that represents the ability to operate machines and robots. Energy is produced by generators. Some generators (such as solar panels) produce energy without consuming any resources. Other generators (such as combustion generators or turbines) consume resources in order to produce energy.
  * Robots have a battery that stores energy for them to use. If the battery runs low, they will try to recharge it as soon as they are not doing anything else. If the battery runs out completely, they will operate very slowly and inefficiently until it is recharged.
  * Machines do not have a battery and consume energy continuously while they are operating. If a machine does not receive enough energy, it will operate at a reduced speed/efficiency.

## How can the player interact with the world?

* Designation: The player designates areas to be cleared of obstacles and designates the placement of factory rooms and machines. Robots act upon these designations and are in charge of collecting necessary materials to carry out the tasks. The player can use a blueprint system for rapid construction of frequently-used systems.
* Task Prioritization: The player can view all active and pending tasks to be completed and raise or lower the priority of individual tasks. This is useful because the player has a limited number of robots available to carry out tasks and it is not easy to make more on-demand. Therefore, when looking to expand rapidly, some tasks will be more or less important than others. 
* Task Grouping: Robots can be assigned to handle tasks in a specified area or from specified locations only. This is useful for the player to manage because it can be used to optimize the spatial locality of robots.

## What is the core gameplay loop?

* Explore to find a new resource or new area to build
* Connect the new resource or area to the existing base
* Automate extraction of the resource
* Automate processing of the resource
* Automate manufacturing with the resource
* Spend resources to research new technologies or improve existing processes

## What are this game's unique gameplay propositions?

* Some manufactured products have quality attributes. Quality affects how well a product performs when it is in use. Low quality products may cause a machine or robot to perform below specification, or may be more likely to fail. High quality products may improve performance, or may be less likely to fail.
* Some materials are interchangeable in recipes. Different materials have different properties, which affects where they are most useful and the quality of products made with them.
* In addition to unlocking new technologies, the player can spend resources to optimize processes for higher volume, higher throughput, higher quality, or better reliability.
* The player can spend resources to discover new applications of existing resources, or discover new resources that can be used.

# Target Audience

## What does the target audience enjoy?

* Thoughtful complexity
* Meaningful progression 
* Respect for the player's time
* Watching complex systems work, watching complex systems achieve a goal
* Power fantasy of having created and run a complex system
* Showing off creations and ideas
* Solving problems and overcoming challenges by means other than violence

## What unusual features does the target audience appreciate?

* Linux builds
* Mechanical transparency, details of processes and systems available if they are needed, "showing one's work" with respect to calculations
* Endless replayability
* Fine-tuned settings
* Modding
* Cooperative play

## What unpleasantness will the target audience tolerate?

* High complexity and levels of complexity
* Slow overall play to the eventual goal
* Lack of competitive multiplayer
* Lack of explicit narrative or story
* Unrealistic graphics
* The requirement that serious design skills are needed to play well
* The requirement that mathematical skill is needed to play well
* No clear win condition, or the win condition is very far off
* Imperfect realism
* Use of symbolic abstractions
* Information density
* Use of external guides or documentation to know what to expect or how to do certain things

## What unpleasantness will the target audience reject?

* Permanent loss of progress or permadeath
* Lack of a clear direction or a clear path forward
* Repetitive need for manual intervention
* Optimal playstyles or builds, "there's only one way to do it", dominant strategy
* Bias against "building big" or using certain gameplay features because they result in poor performance
* Unbalanced gameplay mechanics, exploits that trivialize the game, oversights that make progression impossible
* Situations where the best way to make progress is to wait and do nothing for a very long time ("idle gameplay")
* Crass humour, macho culture, stereotyped characters, gratuitous violence, sexualization, fetishization
* Repetitive story, tutorials that force early-game development along the same lines in every game
* Manual work for longer than necessary in order to establish basic processes
* Attention-demanding messaging

## What other games does the target audience enjoy?

* Factory builders
  * Factorio
  * Satisfactory
  * Dyson Sphere Program
  * Modded Minecraft (GregTech, Mekanism, IC2, Omnifactory)
* Zach-Like programming games
  * Opus Magnum
  * Infinifactory
* Real-time strategy games
  * Age of Empires
  * Starcraft
* Base-builder games
  * Dwarf Fortress
  * Evil Genius
* 4X games
  * Civilization
  * Stellaris
* Simulation games
  * RollerCoaster Tycoon
  * SimCity
* Games with detailed crafting mechanics
  * Atelier series

## Uncertainties

* How important is migration of save files across different versions of the game?
* How can the game be easily differentiated from other games in similar genres?

# Related Work

## Factorio

### What Works

* The game provides many tools for automation and quality-of-life:
  * Blueprints
  * Trains, automated rail schedules
  * Construction and logistic robots
  * Upgrade planner
* The engine is highly optimized and designed to simulate very large factories.
* Procedurally generated maps make different playthroughs unique.
* Everything in the game is aligned to a 2D grid, which makes it easy to organize builds.
* Science packs provide a natural resource sink and drive growth in the factory.
* Almost all "problems" in the game arise naturally out of the core gameplay loop ("I need plastic to make the next kind of science pack so I need to exploit a new resource and set up production", "I'm low on iron so I need more mining and smelting", "My research is too slow so I need to expand production").
* Easy access to automation from almost the start of the game means very little waiting around for things to happen or handcrafting/hand-mining (at least in vanilla). Quality of life tools arrive when they are most likely to be relevant (in vanilla).
* Handcrafting is very easy. The player can craft any hand-craftable item if the necessary raw materials are in their inventory. The game will calculate the crafting tree and craft the intermediates automatically.
* The crafting time on items that the player does not need in large quantities right away (e.g. assembling machines) is very short, so the player will not feel bad about putting off automating these things for a while. On the other hand, the crafting time of things like science packs or advanced circuits is very long, so the player will want to automate these things right away (and doing so is always good). The player is forced to craft at least a few science packs by hand so that they can feel how long the crafting time takes and understand that there is a better way. This naturally guides gameplay. Some items cannot be handcrafted at all (from basic processes like smelting iron ore up to oil refining).
* Support for mods is first-class. Downloading and enabling/disabling mods is all done through an in-game mod portal. Mods integrate natively with the game through a Lua API.

### What Doesn't Work

* Lack of proper base building. The usable area is infinite, and you rarely have to do anything special to make it useful (cliff explosives/landfill being the rare exceptions, but often it is easier to build somewhere else). This also takes a potential challenge away of having to build things in a constrained area. (Combat addresses this somewhat, but it's not a perfect solution.)
* No joy in discovering new things.
* Combat is very one-sided against the player at the start of the game, and then becomes essentially a solved problem partway through the game with passive defences like laser turrets that cost no resources except power. Combat can potentially result in permanent loss of progress. Many players turn combat off because it is not an interesting part of gameplay.
* Many large overhaul mods (e.g. Pyanodon's mods) have an extremely slow and grindy early game before good automation tools become available to the player. Quality of life tools are often gated behind hundreds of hours of gameplay because having them is considered "overpowered".
* Base building can be slow because the player avatar has a movement speed and is restricted by terrain and obstacles. Exploration can be slow for the same reason. Construction robots and radars help with this somewhat, but building a base-wide roboport and radar network is not easily done. There are still some things that the player has to do by hand and in person (adjust combinators, rotate parts, change recipes in assembling machines).
* Boring optimal strategies (logistic assemblers surrounded by beacons, optima created by productivity/speed module placement), few interesting decisions. A lot of endgame factories look the same, even when built by different players (city block design).
* Power generation also follows boring optimal strategies (solar panels + accumulators in a specific ratio). Advanced power systems (e.g. nuclear) are not considered viable because of performance concerns at scale. Power becomes a solved problem partway through the game.
* On the one hand, recipes and materials in the vanilla game are often criticized as lacking complexity or depth. On the other hand, many mods (e.g. Bob's mods, Angel's mods, Pyanodon's mods) introduce a lot of complexity for the sake of complexity or "realism". Some processes are difficult to follow (additional mods, or lots of pencils and paper, may be required to figure out what raw materials and recipes are needed to make some eventual end product or design a production line). Automating some intermediates is not immediately useful except as a means to an end in a more complex production line (see also "micro-crafting"). Balancing the complexity of recipes with player progression is not often considered. Sometimes there is no clear path forward.
  * A particularly bad example of this (in my opinion) is in Pyanodon's mods, where the player must find and exploit every basic metal resource in the game (of which there are at least 10) before they are able to set up green science production, and where an extremely large number of intermediate products are necessary in order to automate the second tier of circuits, many of which are not immediately useful for anything else right away and several of which are only used in the production of that specific circuit. The player can easily get discouraged or lose interest at this point because the time and resource investment is too large compared to the payoff.
* Some throughput calculations are surprisingly hard to do, e.g. how quickly an inserter can supply items to an assembling machine or how quickly a train can be unloaded. Most problems are solved by placing more inserters or faster inserters until everything "just works".
* Fluid mechanics are imprecise. Designs such as "pumping stations" are necessary to keep pressure in long-distance pipes. Putting a pump directly on a pipe is usually bad because of fluid pressure mechanics. Fluid pipes are known to cause lag in large factories and players try to avoid them in high-level play.

## Modded Minecraft (GregTech, Mekanism, IndustrialCraft, Omnifactory)

### What Works

* Base building is satisfying. Players that spend lots of time making bases look pretty will have things to show off to others and potentially make them curious about the game.
* Exploration is satisfying. There are practical reasons to explore (uncovering ore veins, finding wild bees, raiding villages) as well as aesthetically pleasing reasons to explore (finding a rare structure, a beautiful forest, a rare biome).
* Everything in the game is aligned to a 3D grid, which makes it easy to organize builds.
* Most technology mods have a well-defined progression (e.g. Mekanism's tiered components and circuits, GregTech's voltage tiers and materials) and this guides gameplay.
* Opportunities for players to make interesting decisions, build complicated machines and watch them work, explore new systems.
* Mods such as GregTech make better machines and technology available gradually, and new processes possible. Many mods focus on the processing and extraction of resources from ores as a key mechanic.
* Mods such as GregTech introduce alternate processing chains for resources (many ores yield iron, nickel, copper, silver, gold, etc. as byproducts of different processing steps) and resources that can be obtained through many different means (electrolysis of many ores yields hydrogen and oxygen gas as a byproduct). Ores can be processed in different ways depending on the technology that is available and what byproducts are desirable.
  * The circuit progression mechanic in GregTech and Omnifactory explores an interesting design space, where the player must rely on expensive recipes to "bootstrap" the construction of machines that both provide an alternate, less expensive recipe and allow the construction of the next tier of circuit with a recipe that is also initially expensive.
* Mods such as GregTech introduce interesting design challenges (the Cleanroom multiblock, for example, in which machines have to be built in a highly restricted space that the player cannot easily access once it is running).
* Support for mods (in vanilla Minecraft itself) allows for the game to be extended and enhanced.

### What Doesn't Work

* Many large overhaul mods (e.g. GregTech) have an extremely slow and grindy early game before good automation tools become available to the player. Early processes take a long time, especially when power is limited. Idle gameplay is encouraged.
* Combat is not interesting and often extremely one-sided. Hostile mob encounters can result in permanent loss of progress.
* In some mods (e.g. GregTech), making small mistakes can result in permanent loss of progress (incorrect voltages/amperages causing fires and machine explosions). A cascading failure can destroy an entire factory and the storage of many items and send the player back to the Stone Age.
* Knowledge of advanced engine mechanics is necessary to make things work (chunkloading, chunk boundaries).
* Base building is not really possible to automate. There are no blueprint tools or automated construction tools. Players generally cannot scale up a production line by automatically duplicating an existing setup or designating a blueprint for automatic construction.
* Player logistics are generally very limited. Factories do not have many tools for satisfying player conditions such as "keep at least this many of a manufactured item in stock in my storage system". Tools and machines from different mods often do not work well together, and trying to make them communicate often reduces to a lowest common denominator (redstone) where it is supported. Logistics often reduce to "put everything in an Applied Energistics ME system, which can store huge numbers of items in a searchable index and can also automate on-demand crafting and processing"
* Power generation mechanics tend to follow a boring optimal strategy (Numismatic Dynamos in Omnifactory, Bio-Generators in Mekanism). Passive power solutions tend to be the norm because anything else is considered too complex or too high-maintenance for the potential gain.
* Long-distance power transmission is very rarely considered. Often, magic blocks that teleport energy are used because running a giant wire across the map is prohibitively expensive.
* Long-distance transportation solutions such as minecarts exist, but are rarely used in modded play because the player has no reason to do so:
  * Mining by hand sometimes provides all the resources the player needs, obviating the need to build outposts and forward bases
  * Engine limitations such as chunkloading encourage the player to keep all of their important machines spatially local to where they spend the most time
  * There are often other ways to get large quantities of resources automatically or semi-automatically (e.g. Omnifactory's microminers and Deep Mob Learning, which provide 99% of the resources needed by a base in a permanently renewable fashion as soon as they are available, or any mod that provides "void mining" or "bedrock mining")
  * The player does not have the tools necessary to exploit these solutions, such as automated rail schedules or long-distance power transmission
  * The player has strictly better solutions, such as instant resource teleportation across any distance and between dimensions (Applied Energistics ME systems providing instant access to resources anywhere in a base over a single cable, Tesseract spam in 1.7.10)
* Redstone contraptions are not easy to build or maintain. Often, compact redstone tools such as logic gates are not provided, forcing players to use lots of resources and space for simple logic circuits.
* "Magic blocks", i.e. powerful machines that do everything, are the norm, although this is considered uninteresting. On the other hand, making a lot of different machines and moving resources around is not always easy.
* Vanilla Minecraft does not play nicely with automation and large builds, significantly limiting the effective size of the player's base.
* Some mods force significant time investment to get access to new features (e.g. effort expended to find ore veins to get access to necessary resources; handcrafting and storage management before automation is available).
* Handcrafting is clunky as the player has limited inventory space and no personal logistics. "Micro-crafting" is considered a flaw in some mods, where large quantities of many basic parts must be crafted individually (sometimes due to limitations of the crafting grid). Items cannot be crafted if any directly-required ingredient is not available.
* There is not usually a resource sink requiring always-on automation. A lot of mid-game automation involves "on-demand" autocrafting, usually done with another mod such as Applied Energistics. As a consequence, early-game automation is often skipped in favour of rushing to get access to this mod as soon as possible because of the magnitude of the problems it solves. For the same reason, the lack of a real need for large amounts of resources outside of potential end-game goals may cause players to avoid complex processing techniques (e.g. Mekanism's ore quintupling, GregTech's thermal centrifuge processes) because the rewards for setting it up do not justify the investment of time and resources.
* Even automation and logistics systems such as Applied Energistics do not have the built-in tools to perform certain important functions. The way to keep a certain number of a crafted item in stock at all times is not obvious. Support for crafting recipes that require both items and fluids is not a first-class feature, and requires a kludgy workaround implemented by a third-party mod. Support for crafting recipes that require more than 9 separate item stacks is not a first-class feature, and requires a second kludgy workaround implemented by a different third-party mod.
* Progression is often gated by having access to a resource. This can include finding the resource (e.g. going to the moon for titanium in GregTech: New Horizons) and processing the resource (e.g. building the Electric Blast Furnace to process aluminium in most GregTech variants). Alternate recipes sometimes exist, but they are not the norm.
* Resource utilization is often not balanced between stages of the game. End-game goals in some modpacks can cause the player to suddenly require millions of ingots of iron, etc. where nothing preceding this in the game required more than a stack or two at a time. This means that players who reach the end-game have not scaled up their production to be ready to tackle these goals, and will hit a progression wall.
* Player avatar has a movement speed and reach, and is restricted by terrain and obstacles.
* A lot of things in modded Minecraft are the way they are because of engine limitations (for example, the capacity of a bucket, or the inability of the player to select which processing recipe a machine will perform).
* Some mods (such as GregTech) have maintenance mechanics that require frequent manual intervention by the player (this can be automated much later in the game, but it is expensive and non-trivial to do so).
* In-game documentation is non-existent for many large mods. Important information is not explained by the mods in-game (e.g. how GregTech voltage and current work).
* The player is encouraged to build single machines that are very fast instead of building multiple machines that work in parallel. Parallelization is often surprisingly extremely difficult to do. Distributing items between banks of machines is not always easy. For some cases where multiple ingredients are required in a specific ratio (e.g. making bronze or steel), this can be very difficult to balance, especially if some ingredients are shared between multiple recipes.
* Circuit progression has a fatal flaw: the expensive progression recipes for more advanced circuits become obsolete the first time they are crafted because they unlock the next tier of machines and recipes to enable cheaper manufacturing of the same tier of circuit.
* Many mods introduce an extremely large number of different machines, which must be built individually. Machines choose the recipe they perform based on the inputs they are given and the type of machine. This leads players to build early-game "machine shops" with one of every basic machine for semi-automatic processing. Later in the game, it becomes very difficult to keep track of the different types of machines as well as what they are producing without explicit labels (such as signs). 
* It is not easy to replace or upgrade machines. In some mods, such as GregTech and Omnifactory, connecting a machine to the wrong supply voltage will cause it to explode or not perform at 100% efficiency (because it does not get enough power). This means that machines cannot be upgraded in place without also replacing most of the power connections, which will affect any other machine connected to the same supply. 
* Some high-tier machines are prohibitively expensive to build with respect to required materials and time needed to build all of their parts, to the point where players are encouraged to use lower-tier machines even when significantly better machines are available (e.g. Omnifactory making LuV+ (Tier 6+) machines require components that must be manufactured very, very slowly in an Assembly Line, which is also difficult to parallelize, and requiring resources that are hard to get, whereas IV (Tier 5) machines can be automatically crafted very quickly and from resources that are readily available)
* Mod support is not first-class. Mods must be downloaded from third-party websites and a third-party mod loader must be used. A mod can contain arbitrary Java code and could theoretically change the game in any way, potentially causing conflicts with the base game or other mods.

## Satisfactory

### What Works

* The game is graphically advanced and the planet feels like a living, breathing world.
* There are areas on the map that are hazardous to the player until they get access to technology to deal with these problems (e.g. toxic gas clouds that require a hazmat suit).
* Alternative recipe options can be discovered and researched later in the game to get more value out of materials.
* Mods are available to enhance gameplay with new additions.

### What Doesn't Work

* Static map with static resource deposits makes different playthroughs of this game look and feel the same. There are things to discover in the world, but their locations are fixed and can be looked up. Many discoverable things have no in-game use (Mercer Spheres, Somersloops).
* 3D first-person perspective makes it very difficult to keep track of a large factory. Machines do not indicate to the player what they are making (except maybe by looking at the output belt to see what's coming out).
* No player logistics.
* Player avatar has a movement speed and reach and is restricted by terrain and obstacles.
* Long-distance transportation tools are available, but don't work well (trains cannot share tracks, road vehicles must be manually driven to teach them where to go and have no way of recovering from crashes/deadlocks). Most long-distance transportation reduces to kilometers of transport belts running across the map.
* Although the map is very large, engine limitations restrict the ultimate size of a factory.
* The production goals are constantly changing, which means that automation is not always meaningful. Some players handcraft their way through the early game even when automation exists and is easy to set up, because they know the goals will change after they are completed (so the gameplay goal becomes "make 50 iron sticks, hand them in, make 50 concrete, hand it in, etc." knowing that once the first bundle of iron sticks is handed in, they will not be requested again). Handcrafting is easy and trivial (select the recipe and hold down the crafting button).
* The factory never has interesting problems to deal with. Resource patches are infinite (because the world is finite), so once a source of iron is exploited, it is a solved problem forever (modulo two potential mining drill upgrades). 
* The production limit for every item in the game is finite and can be computed easily. The power production limit is also finite. The player can eventually reach a "dead state" where the factory cannot physically grow any further.
* Combat is uninteresting (hit the enemy with a stick until it disappears) and only a few basic enemy types are encountered. Enemies never come to the player or try to mess with the factory in any way. Resource deposits are usually guarded by a single feral hog, so players come to expect this and won't be surprised. Some enemies are visually scary (the game has an arachnophobia option to remove the 3D model of several spider-like enemies).
* Nothing in the game is aligned to a grid, which makes it very difficult to organize builds. Constructed square floors are available but machines do not snap to them (apart from being placed on the surface) or align to other machines. Conveyor belts can be built freely through 3D space with turning radius and height limitations, but running multiple belts parallel to each other isn't always easy.
* Better power options come later than they would be useful. Coal power is relatively far into the technology tree. Power in the early game is produced by biomass generators. The first two generators come for free with the main hub building, but they must be hand-fed by the player. Later on, the player can build additional biomass generators that are belt-fed. However, trees and leaves can only be collected manually. As a result, the early game requires the player to perform constant upkeep and collection of a resource that cannot be automated.
* Mod support is not first-class. Mods must be downloaded from a third-party website and a third-party mod loader must be used. Mods can contain arbitrary C++ code.
* Some items (e.g. plutonium waste) cannot be discarded or destroyed in any way. They accumulate forever and cannot be used for crafting or converted into a more useful resource. There is no way to deal with these items except to build a huge amount of storage and hope that it lasts long enough for the player to complete the game. (The recommended strategy given in the Satisfactory wiki for dealing with waste is to build dozens of connected industrial storage containers at the edge of the map and hope that storage space never becomes a problem.) Since the map is finite, this also puts a theoretical upper bound on the length of time that the game can be played before the entire map is filled with nuclear waste disposal containers (or, potentially more likely, before the map is so polluted with radiation from nuclear waste that the player gets radiation poisoning and dies as soon as they respawn).


## Evil Genius

### What Works

* Base building aspects are satisfying.
* The game is visually appealing, and the visual design plays well with the theming of the game (vaguely 1960s spy thriller spoof).
* Players can build complex devices to trap enemy agents and deal with them automatically.
* Enemy agents have a number of ways of getting into a base, and of causing trouble while they're there. Players are rewarded for building well-designed and well-guarded bases. 
* The player has an omniscient viewpoint even though a player avatar (the Evil Genius) exists in the game. The player can order construction anywhere they can see. The player can pause the game to think and make decisions. Construction can be designated while the game is paused.
* Limited build area introduces a constraint to base design.
* Everything in the game is aligned to a 2D grid, which makes base building and organization easy.

### What Doesn't Work

* Research and missions are essentially just a time-gate (you can throw more minions at a mission to make it go faster, reduce heat, etc. but this is very imprecise) and are not satisfying to complete.
* Resource management is not an interesting problem to solve. Minions are available in infinite supply over time and are totally expendable.
* In contrast to the base design, the world map plays and feels like an abstraction of a system that could be much richer and more complex.
* Research and missions must be constantly micromanaged.
* Cannot directly control minions. Cannot prioritize tasks ("capture these two agents, but capture the agent about to get away first"). No insight into how minions choose tasks to perform and no way to set task preferences (scientists will spend time hauling body bags around the base instead of doing important research that only they can do). AI task scheduling can result in unintuitive "optimum" builds (have a single fire extinguisher no matter how big the base is because of the way the firefighting code works).
* The automation aspect of the game is limited. For the most part, your lair runs itself, and operations such as research or mission coordination are done by your minions without meaningful player interaction.
* Some aspects of the game, especially the first in the series, have not aged well due to crass humour and stereotyping.

## Dwarf Fortress

### What Works

* Extremely high level of detail in the simulation is very satisfying.
* Base building aspects are satisfying. Exploration is interesting.
* Enemy raiders, thieves, and sieges, and forgotten beasts, have a large number of ways of accessing the fortress and goals to accomplish while they're there. Players are rewarded for well-designed, well-guarded/well-defended bases.
* Omniscient top-down view allows players to move quickly between different areas of attention, make changes or designations in many different parts of the map, and oversee production. The player can pause the game to make decisions, order designations, and assess the situation.
* Base design impacts the work efficiency of the dwarves, who move slower when burdened with heavy objects, need to travel through the fortress to get materials, and slow each other down when travelling through cramped corridors.
* Procedural generation and lack of a fixed story make different playthroughs unique.
* Caravans provide a sink for created goods and a way to get access to items or materials that are hard to produce.
* Everything in the game is aligned to a 3D grid.
* Modding is supported and the data files ("raws") of the game can be edited to tweak various gameplay aspects.
* Task designations ("labours") allow for control over which dwarves can do which jobs (so that, for example, metalworkers are not hauling refuse around the fort instead of forging weapons and armour).

### What Doesn't Work

* No direct control over units makes it hard to get specific things done and make sure processes are working smoothly all the time.
* The game is simulation-first, and gameplay/fun factor suffers (in my opinion)
* Extremely, infamously steep learning curve.
* Lack of feedback provided to the player on important factors (e.g. dwarves in a bad mood, food stocks running out) makes micromanaging necessary for strong play.
* Micromanaging is necessary for some aspects of base-building as well (if I want to build a dining room with five tables and chairs, the tables and chairs have to be built before I can designate where they will go).
* Clunky user interface necessitates third-party tools to integrate with the game and make common tasks easy (e.g. managing labours on a large number of dwarves).
* The game does not make it obvious why certain things should be done or what might be important, until potentially it's too late (why do I want alcohol, why aren't my hunters/fishers bringing back food, why aren't my dwarves doing the jobs I want them to do)
* The game does not make it obvious how to do certain things (there are enemies attacking my fortress, how do I fight them or make them go away?)
* Permanent loss of progress and permanent game end conditions. Randomness associated with these events (e.g. a fell mood causing a dwarf to murder another dwarf to obtain crafting materials).
* The availability of important resources (wood, iron, coal) is unpredictable and not guaranteed in every location.
* Some game mechanics (movement of fluids, temperature, large numbers of pets) are known to reduce game performance and players are encouraged to either not use these features or engage in workarounds to mitigate the performance drop.
* In fortress mode, the player has a limited ability to interact with the ongoing narrative arcs in the world. A lot of the things your dwarves can do have limited practical value (such as writing books or composing songs). 
* Dwarves have moods, relationships, and preferences, but these interactions and systems are only just barely exposed to the player. Understanding how to make dwarves personally satisfied requires lots of micromanagement, or else one-size-fits-all solutions like waterfalls in the dining room. Sometimes dwarves will do things that seem to serve no purpose except to waste time (why are all of my dwarves randomly throwing a party when they should be working?).
* The third dimension is important in this game but the default view only shows a 2D slice. Understanding ramps, channels, stairs, etc. requires flipping back and forth between different views.
* Modding may be limited to alteration of features that are already in the game as opposed to adding completely new systems. 

## Atelier Series games

### What Works

* Very detailed crafting system where the quality and attributes of ingredients directly influence the end product.
* Combat is fast-paced and flows well. The player can craft better weapons, armour, and items to aid their party in combat.
* The player can craft better gathering tools to help them exploit new resources or make it easier to find rare resources / high quality resources.
* The quality of resources and crafting materials influences the strength of the final product (higher-quality weapons do more damage, higher-quality armour provides better protection, higher-quality consumables have stronger effects). Players are encouraged to pay attention to quality and craft the highest-quality products they can. 
* Beautiful graphics make the world a pleasant place to explore.
* There are lots of places to go and secrets to find in the world.
* Resources spawn at fixed locations on the map, so once they are discovered the player can easily re-visit those locations to collect what they need. As the player gains access to new gathering tools, existing resource deposits yield new/different resources.

### What Doesn't Work

* Once things like resource duplication are unlocked, a lot of the joy of crafting vanishes.
* Positive feedback loops destroy gameplay balance and trivialize crafting, making it too easy to get 999 quality items and top-tier crafting materials with stacking bonuses on weapons/armour.
* No way to automate batch crafting of commonly used items.
* Resource extraction must be performed manually. Farming exists and can produce any resource the player has gathered before, but it is extremely limited in scale and the obtained resources are random within a given category.

## Infinifactory

### What Works

* Story-driven progression introduces new factory components slowly and ensures the player has a good working knowledge of them before unlocking another component.
* Players are encouraged to optimize their designs for speed and/or area. However, progression is not gated on doing so; the only requirement is that the desired product be output in the desired quantity.
* The game is visually pleasing to look at and the visual design fits the aesthetic and narrative (building factories on alien planets)
* Factory components perform simple functions, but can be combined in interesting ways. "Crafting" functions are performed in-world in 3D space.
* Often, space limitations are a factor, as products take up large volumes and can collide with each other, and the total build area is restricted.
* 3D factory construction with total freedom of movement of the character allows for the full build volume to be used in interesting and creative ways.
* Everything in the game is built on a 3D grid, which makes it easy to build.
* Logic gates and controllable parts allow for creative builds in sandbox mode (e.g. cellular automata).
* The game can be paused or slowed down to debug a factory. The factory can be reset at any time and as often as needed in order to fix or improve the design. The player has as much time as they need to think through a solution.

### What Doesn't Work

* The puzzles and end products are the same in every game. The player might come up with different solutions in different playthroughs, but the specific problems being solved are identical.
* Level-based progression means that the player only has the opportunity to build small factories that make one or two things, instead of large planet-wide factories.
* Factory blocks have zero cost and are available in unlimited supply with no restriction.
* Exploiting gameplay mechanics has led to unintended puzzle solutions, such as scuzz blocks (factory blocks that become welded to input items in order to make them easier to manipulate, then destroyed at the end of the factory) and "giant rotating arms" (lines of factory blocks that allow for items to be moved very large distances across the factory in a single step, exploiting the fact that a rotator has infinite torque and can rotate an object of any dimensions exactly 90 degrees in a single step). These solutions were considered un-fun by the community because their use inherently means that a factory cannot run infinitely and is therefore not in the spirit of the game (since there is no way to get more factory blocks while the factory is running), and that GRA solutions are often far superior with less effort. This led to a schism in the leaderboards and community between GRA and no-GRA solutions because many clever solutions were displaced. Scuzz blocks were eventually removed from the game by the developers, but GRAs were deliberately left in place.
* The player cannot build anything while the factory is running, even while the simulation is paused. It may be difficult to visualize the previous positions of important components while moving through the factory. 

# Terminology

## What is the device called which transfers items between machines / in and out of machines?

* **Factorio**: inserters. Moves items one at a time from one tile to the opposite tile. Automatically takes from / inserts into inventories and machines. The throughput of an inserter is actually quite difficult to calculate. Better inserters have faster movement speeds, or can interact with things that are two tiles away. Other inserters can move multiple items at once when moving between inventories/machines, e.g. when unloading trains into chests. Modded inserters are adjustable and can have their input and output "targets" set to any tile within a certain distance. Some inserters can be filtered to take specific items or ignore specific items. The name is a bit of a misnomer because inserters do more than just insert items into machines. Modded versions of Factorio also make **loaders** available. Loaders connect a machine or inventory directly to a belt and input/output items at the same rate as the belt.
* **Vanilla Minecraft**: hoppers. Hoppers have an inventory and can take items out of an inventory they are placed below and insert items into an inventory either below them or to one side. This includes machines like furnaces. Transporting items upwards requires creative leverage of gameplay mechanics and physics, and can't be done with vanilla hoppers. Hoppers can also collect items dropped on them in the world.
* **Thermal Expansion**: servos/retrievers. Items move through itemducts and are pulled from machines using servos, which fit on the side of an itemduct attached to a machine. Servos have a transfer rate and can be enabled/disabled with logic signals (redstone). Servos can also filter which items they will move or ignore. Servos can be configured to send items to the nearest destination first, or to send items round-robin to multiple destinations. Retrievers will pull items into a machine through a connected itemduct from any number of sources.
* **GregTech**: conveyor belts and robot arms. Conveyor belts attach to the faces of machines or chests and automatically import or export a fixed number of items per second from an adjacent inventory. Robot arms attach in the same way, but can be configured to filter items, move a certain number of items at a time, or keep an inventory stocked with a maximum number of items (this is important in some cases to avoid overfilling machines that have multiple inputs). The throughput of conveyor belts and robot arms is adjustable, but the maximum rate is clearly labelled for each tier of part. Instead of conveyor belts in the world, "item pipes" are used to transport items over longer distances.
* **Mekanism**: Logistical Sorter. This machine connects to a network of Logistical Transporters (item pipes) that can be coloured to indicate different destinations. Logistical Sorters extract items from a connected machine and insert the item into item pipes. The items can be routed by specifying different colour destinations for different items. Mekanism machines can also auto-output into item pipes and can specify routing information for output items.
* **Satisfactory**: these don't exist. Every machine has one or more "ports" that connect directly to conveyor belts for input and output. The throughput of a machine is determined by the base crafting time of the recipe, how much the machine is overclocked or underclocked (which applies a multiplier to crafting time), and the throughput of the belts used for input/output.
* **Infinifactory**: these don't exist. All assembly is done in-world with welders, eviscerators, painters, etc. There is exactly one tier of conveyor belt. The player can adjust the rate at which items are produced from the input containers to make the factory faster or slower, but the conveyor belt can always keep up.
* **Dyson Sphere Program**: sorters. Some buildings cannot be directly belt-fed. Sorters take items off of belts and input them into machines, or take items out of machines and output them onto belts. Sorters can also directly connect buildings. Sorters must be attached to pre-defined points on a building. The throughput of sorters is easy to calculate. Sorters can stretch across multiple tiles, but this affects their throughput. Sorters can be configured to filter a specific item, and ignore other items that are within reach. The name seems like a misnomer as sorters do not have the ability to put items in different places based on some decision logic; they can only decide to move an item to a fixed destination or leave it alone.
* **Opus Magnum**: grabbers/arms. Arms can rotate to one of six fixed angles. Arms do not collide with each other, but the items they are holding do. Arms always perform one full operation per cycle, no matter how far they need to move. Some arms have multiple grabbers in order to move more things at the same time. Some arms can extend and retract. Some arms can move along a track.
* **Stardew Valley**: hoppers. Hoppers automatically load items into machines. Hoppers cannot remove items from machines automatically. The player must remove each item as it finishes crafting in order for the next item to be loaded.
* **SpaceChem**: Waldos. This borrows a real-world term for remote manipulators. Waldos are restricted to moving around within the reactor, and there is a limit of two per reactor. Waldos do not collide with each other, but the items they are carrying do. Waldos are programmed by moving on a fixed track and following instructions on each tile they cross.