# Code Structure

## Classes

### Program  
This class only contains the main method, which will initially start a game when the program is run.

### Services  
Services is fully public and contains methods that will be used throughout the program in multiple classes.

### Game  
This holds the game object. In addition to giving the player a short introduction, the game keeps track of both the player's state and what level the player is currently on. It will advance the player to subsequent levels upon completion of the current level.

### Player  
Inside the player object is where his name, stats, and bag is stored. This will only be created once per game, but it will be modified frequently as the player is playing. Stats may change, health may decrease and increase, and the bag will gain and lose items. The only thing that won't change is the player's name (probably).

### Bag  
One bag object will also be created per game. This is stored inside the player and can be accessed through the player. It keeps track of how many items are in the bag, what the maximum capacity of the bag is (this can change), and exactly which items are in the bag.

### Item  
Item objects are what are stored within the bag. How items are going to actually be used is still not decided; it may or may not vary depending on which scenario the player is in how he can access and use items. Regardless of how their use ends up being implemented, they currently store a name, description, power level (may or may not be used), and a boolean to show whether the item is for friendly use (may or may not be used).

### Scenario  
This is mostly used as a structure for each specific scenario. Each scenario will be written as a class that inherits from this class. It contains methods that will be reused inside specific scenarios as well as the player currently playing the scenario and his position within that scenario.

### Specific Scenarios  
All other class are the actual scenarios or 'levels' that the player will be playing throughout the course of the game. This is where the majority of the code will actually be. On top of the data will these will inherit from their parent class 'Scenario', they will also contain variables specific to themselves. Upon completion of each scenario it will have to let the 'Game' class know that the scenario was either successful or failed, but this is not implemented yet.