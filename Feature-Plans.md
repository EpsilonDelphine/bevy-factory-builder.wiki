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
* Power distribution (TBD)
* Backup batteries/capacitor banks (TBD)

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
  * If a machine's efficiency drops below a certain threshold or stops working completely due to lack of maintenance, the player is informed via an alert.
  * For basic machines, all that is involved in maintenance is a robot going over to the machine and spending a small amount of time. No resources are needed. 
  * For advanced machines, performing maintenance may involve replacing parts. The old parts can be recycled in various ways.

### Machines

### Graphics

* Simple 2D sprites. The game shows a 2D slice of the 3D world.