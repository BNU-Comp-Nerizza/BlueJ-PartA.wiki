# App06: Zuul Game Console Application
## Description (10 Marks)
The updated version of the game that I have created is inspired on one of popular game of 2020, among us, however this is a simplified text version of the game. The story settings is within the spaceship. The player role would be the astronaut.  

## User Requirements/Game Requirements
### Story
NASA have appointed the player as the captain of the Jupiter Space Project. On the way to Jupiter, you encounter a huge meteorite that cause your spaceship to have an engine failure and landed into Mars.
### Objective
1. Find 5 batteries.
2. Use 5 Batteries to convert it as energy.
3. Once you find all batteries, go to the Engine Room.
### Player
1. Player have score which can be added when the player pick up items
2. Player have energy which can be added when using the item battery
### Items
Each room have different items. There are over 27 items within the game. The player can pick every item and it will be added to the score. However there are only few items that can be used:
1. Battery - used to recharge the energy. Need 5 batteries or the player lose. 
2. Chips - can be used to add score. 
3. Bandaid - can be used to add score. 
### Rooms
There are total of 8 rooms within the game, all based on a spaceship settings:
1. Staff Room 
2. Storage Room
3. Navigation Room 
4. Medical Bay 
5. Oxygen Room 
6. Cafeteria 
7. Security Room 
8. Engine Room 
### Commands
1. Go (+ exit): Go will take you to your destination [i.e. 'go north' will take you to north exit]
2. Quit: it will directly end the game.
3. Help: it will print all the commands list.
4. Look: it will look around the room and print all the list of items in the room.
5. Back: it will take you back to the previous room.
6. Take (+ item): it will take the items that you indicated.
7. Drop (+item): it will drop the item that you indicated  within your inventory.
8. Inventory: carries the list of the items that you have picked up.
9. Use (+items): it will use the items that you have indicated. Note: using battery will convert as energy.
10. Stats: checking the players stats including score and energy.
## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 
![Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App06%20Use%20Cases.jpg)  
### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a class diagram of their completed game* 
The design must be an extension of this basic design.   
![Basic Design](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App06-classes.jpg)
*The student should include a more detailed Class Diagram *
## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | South from Valley  | "Go South" from valley | Enter Slit |  | |    
| 02 | West from Valley | "Go West" from valley | No exit message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
## Game Walkthroughs (Testing 40% of total)
*To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below.
These walkthroughs should include*
1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 3 issues and a total of 10 issues*
## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*