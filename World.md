#The World

##Grid
The world consists of an arbitrarily large grid.  Each cell in the grid can contain an ant, food and pheromones.

|Object     |Limit per cell  |
|---        |---             |
|Ant        |1               |
|Food       |2^32-1          |
|Pheromones |2^32-1          |

##Ants
* Each ant is facing a specific direction, North, South, East, or West.
* Each ant can only observe 2 cells, the one they are on (Here) and the cell in front of them (There).
* Every tick each ant will execute one Tick Code such as moving or turning.

##Time Travel
* An ant may travel forward or back in time, when they do so they maintain their current location, direction and energy level but are now at a different tick.  
* If there was another ant at that location, then that ant dies and all the energy they had is dropped onto the cell as food.