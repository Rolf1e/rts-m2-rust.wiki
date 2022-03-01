# Core

The game state is hold by the `Game` structure. 

Players are an essential parts because they alter the game state by sending actions. 
Actions are defined by two enums `Action` and `MoveState` which respectively are sent and received by clients.
Players should be asked their next actions with the function `request()`.
The decision for the next action is delegate to an trait `TurnStrategyRequester` and an enum `TurnStrategy`. 
Their we should implement a way to retrieve action from a python script (AI) or a player input.

To get a general display of the actual map, `DisplayTrait` is available.
Subscribers can be given in parameters to be notify on updates. 
An other internal observer exist to actually hold the units positions: `PlayGround<T>`. It takes in parameter a unit which should implement `Display` and `HasIdentifier` to display and interact with them easily. 