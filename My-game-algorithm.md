## Update list

* This method gets a string of pokemon and a string of agent
from the client and load them to object pokemon 
and object agent.

@param p_json : string of pokemon in a json Format      
@param a_json : string of agent   in a json Format  

[](https://github.com/B-O-Y-group/OOP-Ex4/blob/master/client_python/Characters/MyGame.py#L39)

## Call of duty

* This method sets pokemon for each agent by calling allocate method below.

[call_of_duty](https://github.com/B-O-Y-group/OOP-Ex4/blob/master/client_python/Characters/MyGame.py#L75)

## Allocate 

* This method is the main algorithm of the game
the method allocates and defines for each agent his path
and the Pokemon to catch. 

* listAgent : list of agent     
* pok: Pokemon. 
[Allocate](https://github.com/B-O-Y-group/OOP-Ex4/blob/master/client_python/Characters/MyGame.py#L90)

## Is on the way

* pokSrc: the source of the edge the pokemon is on.      
* pokDest: the destination of the edge the pokemon is on.  
* explore: list of the path of the agent.

* return true if the edge on which the Pokemon is located is in the agent path list.  

[Is_on_the_way](https://github.com/B-O-Y-group/OOP-Ex4/blob/master/client_python/Characters/MyGame.py#L127)

## Find edge

* this method gets the pokemon position and determines the edge of this specific pokemon
by calculating the distance between the pokemon position and every edge node. 

@param pokPos: the position of the pokemon in the graph.

@param type: pokemon type if negative then the src < dest  else  src > dest.

* return: the edge on which pokemon is on. 

[Find_edge](https://github.com/B-O-Y-group/OOP-Ex4/blob/master/client_python/Characters/MyGame.py#L146)

## Is on

* pokPos: the position of the Pokemon in graph.
* srcPos: src node.
* destPos: dest node.

* return the destination of the pokemon to the edge.

[Is_on](https://github.com/B-O-Y-group/OOP-Ex4/blob/master/client_python/Characters/MyGame.py#L164)

## Shortest path

* This algorithm using dijkstra and search for each node the maximum weight from him to all the other
and then search for the minimum of all the max weight of each the return is the node we find.

[Shortest_path](https://github.com/B-O-Y-group/OOP-Ex4/blob/26e870835b4cca7352ae068f89af644d34e1101b/client_python/src/GraphAlgo.py#L152)
