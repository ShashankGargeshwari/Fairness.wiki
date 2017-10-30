The simulation consists of distinctive, modular units that interact with one and other over time in a game theoretic manner. The overarching architecture is as follows:-  

# World
The world is the bounded space within which the simulation takes place. Only objects withing the bounds of the world can influence the simulation.The world is :-  
* partially observable
* deterministic
* sequential
* static
* discrete spatially and temporally  
* multi-agent

using the classification criteria outlined in [Artificial Intelligence, A Modern Approach](https://dcs.abu.edu.ng/staff/abdulrahim-abdulrazaq/courses/cosc208/Artificial%20Intelligence%20A%20Modern%20Approach%20(3rd%20Edition).pdf) by Stuart Russel and Peter Norvig. The simulation is managed by an aptly name Game Manager which sets up the World for simulation and maintains it.
     
## Environment
The elements that make up the environment of the simulation are :- 
* **Entities**  
Entities are the most basic units of existence in the simulation. Every entity has :- 
    * x,y co-ordinates : Tracks where in the world the entity exists
    * Sprite : Visual Sprite that is used by the game engine to render it in the virtual world 
    * Pixels Per Unit : Conversion factor between World Units and screen pixels
    * Update method : Dummy method that can be overridden to perform update tasks
    * Display method : Method to display the the entity in the game world

    An entity, thus, embodies the most basic form of existence (spatial existence, detectability, and representability) in the simulation. All other elements in the simulation derive from this basic device.   

* **Cells**(derives from Entity)  
Cells are the basic units of space (and in terms of implementation, processing as well) that makes up the World. The world is composed of a rect-grid of these cells, and any entity inhabiting the world must be within these cells. Each cell has the following elements :-  
    * Entities : A list of all entities currently inhabiting the cell
    * Insert Method : A method to insert any entity passed through it into the cell
    * Remove Method : A method to remove any entity passed through it from the cell
    * Ping Method : A method to return all entities, or all entities of a particular type residing in the cell
    * Display Method (overriding Entity's Method) : The display method displays the cell, then calls the display method of all entities it contains
    * Update Method (overriding Entity's Method) : The Update method updates the cell, then calls the update method of all entities it contains
* **Food**(derives from Entity)  
Food is an environmental entity that Agents in the game seek. Food is the necessary driving force required by the Agents of the world to carry out actions, and hence, has been programmed to be sought out by Agents. It doesn't possess any unique or extra added properties or functionalities. 

* **Scent**(derives from Entity)  
Scent is the artifact left behind by the player whenever it leaves a cell. The scent provides a rudimentary form of extrinsic memory that helps the player make better decisions. A Scent object has :  
    * Player ID : tracks the world ID of the agent that left behind the scent
    * Strength : tracks the magnitude of the scent 
    * Update (overriding Entity's method) : the Update method diminishes the Strength of the scent by one unit every frame of the simulation. If the Strength is nil, it keeps it at nil (at least for now)
 
## Agents
* **Players**(derives from Entity)
The Agents in the world are termed "Players", in line with the Game Theoretic underpinnings of the project. Although Players derive from the basic Entity class, 
they improve vastly over it to cater to their needs. They contain :-  
    * Energy : The Energy stat determines the ability of a player to carry out any choice it has made
    * Health : The Health stat determines whether the player is dead or alive
    * Kindness : The Kindness stat determines how kind the player will be to other players during their interactions i.e. games
    * Next Option : the next option tracks the next action / option the will be carried out by the player in the upcoming time frame
    * Option Movement : the options contain the various valid moves a player can make. It holds the x and y deltas to be executed to perform a particular motion. Overall, the player can move forward and back along 4 axes in the rect-grid
    * Move Method : the move method repositions the player in the world according to the Next Option choice that has been computed by its Game Theoretic brain
    * Simulate Game Method (must ideally be called update method): this is the place where the bulk of decision making is being done. Whenever this method i* Display Method (overriding Entity's Method) : The display method displays the cell, then calls the display method of all entities it contains called, the Agent : 
        1. Polls a 5*5 grid of cells which it is centered in. This represents the vision of the player
        2. Builds a Pay Off table by including all players within its "Vision Grid", simulating all possible combinations of moves of all players, evaluating these outcomes (in sometimes heuristic ways) and including these payoffs in the game table. The following list of different kinds of cells casts some light on how these payoffs are determined. The list represents ascending payoffs and hence, increased desirability of such cells. 
            * Cells out of the bounds of the world
            * Cells with other players
            * Cells with a scent. Payoff negatively related to magnitude of scent
            * Empty Cells
            * Cells with food in adjacent Cells. Payoff positively related to number of adjacent cells with food in them 
            * Cells with food 
            * Cells with food in them and adjacent cells. Payoff positively related to number of adjacent cells with food in them 
        3. Solves the Game Table using Game Theory and obtains the mixed strategy profile for the current situation
        4. Choosing one of the many possible options it has weighted by the mixed strategy profile and updating its Next Option variable   