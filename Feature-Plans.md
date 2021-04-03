# V1 (Bevy example / tech demo)

## High-Level Goals

* The end product will not be a finished, complete, and polished game. It will be a demonstration of the Bevy engine in the context of making a factory-builder game, and an example of how such a game might be implemented.
* The product should demonstrate a number of important/interesting features that are relevant for a factory-builder game:
  * Procedurally-generated map and resources
  * Robots that work to carry out tasks, move items, and build the factory
  * Automated resource extraction
  * Automated transportation of resources around the factory
  * Machines that process resources into useful products
  * Automated input/output between resources and machines
  * Power generation and power networks
  * Research as a resource sink, encouraging continuous flow and automation
  * The need to explore and expand to find new resources and grow the factory
* The product should have a goal that the player can complete in about 4-5 hours of play.
* The product should support saving and loading the game, to demonstrate how this can be done.
* The code should be commented and documented where possible so that others can learn from it, understand it, and potentially reuse it.
* The code should include appropriate automated tests to validate functionality of game systems.
* The code should avoid overly clever or narrow optimizations if these would sacrifice readability or comprehensibility of the code as a learning example.

## Specific Features

### Item Transportation

* Conveyor belts to move items around the factory on the same level.
* "Vias" to move items vertically. Basic vias work across two vertical levels (i.e. moving items either up one level or down one level).
* Conveyor belts and vias have a fixed throughput measured in items transferred per second.
* Loader/hopper/inserter/name TBD device to perform item input/output from machines. These have a fixed throughput and can interact directly with belts. They can be configured to filter on the items they interact with.
* Storage containers can be used as buffers or supply depots. They can be configured to act as part of a "logistic system".
  * They can be designated as sources of parts for construction.
  * They can be designated as providers or requesters of items to be moved around the factory by robots.
  * The maximum number of items allowed to be stored in a storage container can be set.
* Small-scale logistic machines are available to sort items and production lines.
  * Splitters take one belt of input and distribute incoming items round-robin between up to three output belts. The outputs can be filtered to accept or reject specific items. The outputs can be assigned different priorities.
  * Mergers take up to three belts of input and coalesce their incoming items round-robin onto one output belt. The inputs can be assigned different priorities.
* Some machines are belt-fed; others require external help to perform input and output.

### Fluid Transportation

* Fluid pipes move fluids around in the factory.
* Pipe systems have a maximum flow rate which depends on the kind of pipe that is used.
* Pumps are used to transfer fluids to and from pipes and storage tanks/machines. Pumps have a maximum flow rate.
* The pressure throughout a system of pipes is constant everywhere. The throughput of a pipe system is balanced between all inputs and all outputs.
* Fluids cannot mix in pipes.
* Robots cannot transport fluids directly. Fluids can be put into barrels, which can be moved around as though they were items.
* The player can click on a button to "emergency drain" a pipe system, tank, or pump and clear it of all fluids.

### Power System

* The player begins the game with a small amount of basic passive power already set up.
* Solar panels produce power passively, but only a small amount. They may require periodic maintenance in order to avoid losing efficiency. Solar panels must be placed where they can see the sky (nothing opaque can be placed directly over top of them).
* Wind turbines produce power passively, but only a small amount. They also require periodic maintenance. Wind turbines operate at maximum efficiency at high altitudes and where they have lots of free space in the same horizontal plane. Obstacles will block the wind and reduce efficiency.
* Combustion generators burn solid or liquid fuels to produce power. In V1, the solid fuel of choice is coal. Combustion generators also require periodic maintenance in order to avoid losing efficiency.
* Backup batteries/capacitor banks (TBD)

For power distribution, there are a few options:
* Power poles with limited connection distance and infinite throughput (in the style of Factorio).
  * Advantages:
    * Power system calculations are very easy (energy in - energy out)
    * Power distribution is easy for the player to reason about (are my machines in range of a power pole, is the power pole hooked up to my generators, do I have enough energy production to supply my factory)
  * Disadvantages:
    * In a 3D environment, the restriction that power poles take up space may not be an interesting limitation to design around.
    * The only real design space for upgrades is in connection distance or distribution range
    * The system is set-and-forget, maintenance would be limited to repairing potential broken connections (and redundant designs would be trivial to achieve)
    * Requires non-intuitive decisions to be made with respect to energy priority (e.g. Factorio accumulators having lower priority than all other energy producers)
* Power poles with limited connection distance and limited distribution capacity, but infinite throughput (in the style of Satisfactory).
  * Advantages:
    * Many of the advantages of the above.
    * Limiting the number of connections adds an interesting but simple restriction to the design space 
    * Better power poles can be made available through research as the game progresses, which will increase the player's ability to build bigger factories more easily while spending fewer resources on power poles.
  * Disadvantages:
    * A common complaint of Satisfactory players is that the maximum number of connections for early-game power poles (4) is too small. This is because, when running a power line through a factory, two connections are taken up by the previous and next power pole in the line. This leaves only two connections for machines (or branching power lines). 
* Power poles with limited connection distance and limited throughput, but which can be connected to any machine (in the style of Redstone Flux conduits).
  * Advantages:
    * Adds a design-space limitation that is realistic without being a major hurdle for players to overcome.
    * Allows for meaningful upgrades throughout to game to get e.g. more powerful substations or transmission lines that can handle more power.
    * Allows for upkeep/maintenance challenges without being too intrusive (power poles could work at reduced efficiency or fail completely)
  * Disadvantages:
    * Power system calculations are a bit harder to do (a network flow must be computed) and this in turn makes the system a little harder to reason about (players may not understand why they can't get the throughput they expect)
    * Could motivate boring optimal strategies (building tons of basic power poles in parallel to increase the maximum flow...but on the other hand, real-life systems do exactly the same thing, and the solution of "if you need more power, build another transmission line" is easy to discover)
    * Requires more micromanagement on the part of the player (which power poles are part of which distribution networks, which machines connect to which power poles)
* Power poles with limited connection distance, limited throughput, and voltage restrictions (i.e. high-voltage transmission line power must be stepped down to lower voltages before it is distributed to machines) (somewhat in the style of IC2/GregTech).
  * Advantages:
    * Adds multiple realistic design-space limitations that are more challenging to overcome
    * Upgrades are meaningful and expand the player's power (higher voltages allow more powerful machines to be used, better long-distance power transmission makes building remote outposts easy)
  * Disadvantages:
    * Keeping track of voltage and current requirements will not be easy and requires extra bookkeeping on the part of players in order to avoid making mistakes.
    * The calculations become more difficult and could be hard to scale up (now the exact per-machine flow of energy has to be computed)
    * Requires a great deal of micromanagement on the part of the player (now it matters which machines connect to which distribution network and how power poles / transformers connect to each other)
    * Upgrading machines under such a system is very difficult because upgrades cannot be done one part at a time, but rather all at once (if there is any mismatch between any machine and the power it receives, it won't work)

### Robots

* Robots are autonomous entities that work with the player to accomplish goals.
* The player cannot directly control their robots.
* The player, and other elements of the factory, can create "tasks" that the robots will try to perform.
* The player can designate tiles for excavation to create new buildable area and uncover resource deposits.
* The player can designate the construction of machines, devices, conveyor belts, fluid pipes, etc. on tiles.
  * Robots will gather the necessary materials for construction and bring them to the build site, then perform construction.
  * If the necessary parts are not available, robots will gather raw materials and craft the parts automatically. Robots can only assemble basic parts. Parts for advanced machines must be manufactured by specialized production lines.
* Robots perform logistic tasks to move items between providing and requesting storage containers.
* Robots perform maintenance tasks to restore the productivity of long-running machines. 
  * Maintenance tasks are created silently and automatically. The threshold at which maintenance is scheduled is customizable.
  * Machines can also be scheduled for periodic preventative maintenance. 
* Some robots are general-purpose, and some are specialized. The player starts the game with a small number of general-purpose robots. As the player researches new technologies, they will be able to assemble more specialized robots. Specializations could include fast construction, more efficient maintenance, fast movement, larger cargo capacity, faster demolition/terrain clearing, etc.
* Since no player avatar exists that has power comparable to robots, there must be a way to escape from the failure state of somehow having no robots. One way to do this is to give the player the option to deploy an "emergency backup robot" if no robots are currently active, or to put this ability on a long cooldown. This should not cost resources, but it should also not be a way to get robots or resources for free (e.g. deploy a backup robot, immediately scrap it for parts, repeat).
  * An alternative here is that robots do not break down or stop working, only slow down / operate at reduced efficiency if they are not properly maintained or provided power. If environmental forces can destroy robots, this won't work. If the player can deactivate robots, they should not be permitted to deactivate their last active robot.
* The player has a limit on the maximum number of robots that can be in operation at once. This can be increased to operate bigger fleets or more powerful robots with bigger demands.
  * For example, the player can build server farms which provide a "CPU time" budget, and each active robot reserves a certain portion of CPU time.
  * A careful balance has to be struck between making early-game population increases affordable and not making them too easy or too good later in the game when resources are more plentiful. One way to do this is to make early-game technology in this space provide a small amount of population which is enough to support early robots, and make late-game robots use proportionally more population the more advanced they become, with late-game technology being significantly more space efficient for the population it supports. (As a worked example with numbers, suppose the limiting resource is called "CPU time". A basic server provides 2 units of CPU time. A basic robot requires 1 unit of free CPU time. Early in the game, basic servers are expensive. Later in the game, an advanced robot requires 5 units of CPU time. At this point, basic servers are less expensive for the resources available to the player, but the number of basic servers required to support each advanced robot is more than the number required to support each basic robot. At this point, the player can build more basic servers and either have a large number of basic robots or a small number of advanced robots. Even later in the game, an advanced server might provide 8 units of CPU time, with a corresponding resource cost. The advanced server should take up a similar amount of space as the basic server so that players will recognize it is a worthwhile upgrade because it provides more CPU time per unit area. It could also be more power-efficient as well. The cost is another factor which would allow players to start with one or two advanced servers and later build many more.)
* Some robots can fly; others travel along the ground.

### Machines

* Machines are stationary entities that perform useful work in the player's factory.
* Machines need to be protected from the elements / external world (e.g. rain, extreme temperatures, dust, pollution)
* Machines are specialized for the kind of work they do, and are flexible in the specific tasks they perform, but are assigned a single task ("recipe") to perform at a time.
  * For example, a smelter cannot perform circuit board assembly; a smelter is capable of smelting many different types of ore; a smelter is designated to perform one specific smelting "recipe" at a time.
* Machines are able to receive items and fluids as inputs, and produce items and fluids as outputs.
* Machines cannot receive items or fluids that are not part of the specific task / "recipe" they are assigned.
  * A machine's recipe can be changed once it is set. If the machine's inputs contain items that do not correspond to the new recipe, they are marked to be cleaned up by robots. If the machine's inputs contain fluids that do not correspond to the new recipe, the remaining fluids are destroyed. The recipe change takes effect after the machine finishes its current operation. Clearing the recipe has the same function, effectively changing the machine from a recipe to "no recipe". (This addresses the issue in games such as Factorio where changing a recipe while a machine is working causes the ingredients to be lost.)
  * If a machine is designated for deconstruction while it is operating, the deconstruction is paused until the current operation finishes. At that point, the machine will stop performing work and mark itself and its contents for deconstruction. (This addresses the issue in games such as Factorio where deconstructing/mining a machine while it is working causes the ingredients to be lost.)
  * A machine can be "emergency stopped", which immediately halts the work it is performing and clears its recipe, but destroys the ingredients in the process.
* Some machines occupy more than one tile of space on the map.
* Generally, machines completely prevent movement through the space they occupy.
* Some machines require maintenance to continue functioning for long periods of time.
  * If a machine's efficiency drops below a certain threshold or stops working completely due to lack of maintenance, the player is informed via an alert.
  * For basic machines, all that is involved in maintenance is a robot going over to the machine and spending a small amount of time. No resources are needed. 
  * For advanced machines, performing maintenance may involve replacing parts. The old parts can be recycled in various ways.
* Machines consume energy while they are operating. If a machine does not get enough energy, it will operate less efficiently (this could mean slower production or lower quality products).

### Construction and Design

* The player can designate the construction of machines, conveyors, power poles, etc. on the map in any visible region.
* The player can designate blocked tiles to be cleared.
* The player can designate the construction of walls, scaffolding, etc.
* The player can use the keyboard and the mouse to make designations. The player can use either individually or both in combination.
* All designations can be suspended, resumed, and cancelled. 
* The player can plan multiple designations at a time in "Design Mode" without immediately making them active. This adds a sort of "transaction" feature to designations. The use case for this feature is planning large builds or designing blueprints.
  * The player can enter Design Mode any time they can make designations.
  * Any designations made in Design Mode are shown to the player as normal, but are not made active as tasks for robots to carry out.
  * Once in Design Mode, the player can exit Design Mode and discard their changes (they are prompted to confirm this). This removes any designations they placed since entering Design Mode. 
  * The player can also confirm their changes, which exits Design Mode and activates all designations made this way.
  * The player can also save their designations as a blueprint. This does not exit Design Mode or make them active.
* The player can pause or resume the game at any time. The player can make designations while the game is paused and while it is running.
* The player can save existing groups of constructions as blueprints. Blueprints can be loaded and placed any number of times.
  * All configurations of machines, etc. that are part of a blueprint are copied and transferred to any newly placed designation.
  * Blueprints can be flipped and rotated freely in the XY plane. The Z axis is more difficult to deal with because conveyor belts cannot point along this axis, so some configurations would not be legal.
  * If a blueprint cannot be placed, the problem area is highlighted and a descriptive error message is shown to the player. The message must tell the player why the blueprint cannot be placed and where the problem is. This is important because the error could be on another Z-level that is not visible to the player when they try to place it.
    * What this also means is that the player must be able to indicate where they want to place a blueprint, keep it there, and look around the map freely without moving that placement -- even if that location is illegal for actually making the designations.
    * This also means that the player must have the ability to "nudge" a blueprint by a unit amount in any direction.

### Recipes
* Recipes have all of the following properties:
  * One or more inputs, which can be items and/or fluids.
  * One or more outputs, which can be items and/or fluids.
  * One or more "process types", which define what machines/robots can perform this recipe.
  * A base time taken to carry out this recipe.
* Recipe outputs can be probabilistic. This can be defined in one of two ways:
  * Outputs can be specified as a mutually exclusive weighted choice (for example, processing uranium could give either a unit of U-238 (weight 993) or U-235 (weight 7) but never both)
  * Outputs can be specified as independent probabilities (for example, making an iron stick from an iron plate could have a 50% change of giving a recyclable waste product like "iron scrap")
* The player can access a "Recipe Explorer" view that allows players to search for recipes that produce a specific item/fluid and recipes that use a specific item/fluid. 
  * Since a mod will absolutely add this, just as mods have added this for Factorio and Minecraft, this should just be a first-class feature.
  * The recipe view should show every important aspect of a recipe (how long it takes to make, what kinds of machines can perform it, etc.)
  * The recipe view allows the player to click on ingredients/products in turn and see how those are produced/used, etc.
  * The player can search for a recipe with text by name, ingredient, or product.

### Graphics

* Simple 2D sprites. The game shows a 2D slice of the 3D world.