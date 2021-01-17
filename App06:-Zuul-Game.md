# App06: Zuul Game Console Application
## Description (10 Marks)
The updated version of the game that I have created is inspired on one of popular game of 2020, among us, however this is a simplified text version of the game. The story settings is within the spaceship. The player role would be the astronaut. The player would be able to use different commands to be able to play the game. 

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
*  Battery - used to recharge the energy. Need 5 batteries or the player lose. 
*  Chips (foods) - can be used/ eaten. Additional points will be added based on the food.
*  Apple/Banana/Orange (foods) - can be used/ eaten. Additional points will be added based on the food.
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
### Map
![Map](https://github.com/BNU-Comp-Nerizza/BlueJ-PartA/blob/master/app06-ZuulGame/Map.PNG)  
### UML Use Case Diagram (20 Marks for 10 use cases)
![UML Use Case Diagram](https://github.com/BNU-Comp-Nerizza/BlueJ-PartA/blob/master/app06-ZuulGame/UseCasediagram.png)  
### UML Class Diagram (20 marks for 10 classes)
The design must be an extension of this basic design.   
![Basic Design](https://github.com/BNU-Comp-Nerizza/BlueJ-PartA/blob/master/app06-ZuulGame/UMLdiagram.png)
*The student should include a more detailed Class Diagram *
## Black Box Testing (40 marks for 20 Black Box Tests)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | Enter Player Name | Player Name | Add Player name in the Story | Pass (Add Player name in the Story) | |    
| 02 | Test Help command | input "help" | Print help (including objective and command list) | Pass (print help)  | |    
| 03 | Test Stats command | input "stats" | Print stats (including name, score and energy) | Pass (print stats) | |   
| 04 | Test inventory command | input "inventory" | Prints empty inventory | Pass (prints empty inventory) | |    
| 05 | Test look command | input "look" | Prints current room of the player | Pass (Prints the current room of the player) | |    
| 06 | Test go command | "Go east" from Staff Room | Go to the east room | Pass (go to east room) | |   
| 07 | Test back command  | input "back" | Go back to prev room (Staff Room) | Pass (went back to previous room) | |    
| 08 | Test go to no exit | "Go west" from Staff Room | No exit message | Pass (prints error message) | |    
| 09 | Test back command again | input "back" | Error back message | Pass (prints error message) | |   
| 10 | Test go command (no exit)  | input "go" | Go where message | Pass (prints error message) | |    
| 11 | Test take command | input "take battery" from Staff Room | Picked Battery, Count Battery + 1 and Add Score (+10) | Pass (Same as expected result) | |    
| 12 | Check inventory | input "inventory" | prints inventory list with battery | Pass (same as expected result | |   
| 13 | Take another item  | input "take chips" | Picked Chips, Count Battery remains the same and Add Score (+5), Total Score must be 15 | Pass (Same as expected result) | |    
| 14 | Check inventory | input "inventory" | prints inventory list with battery and chips | Pass (Same as expected result) | |    
| 15 | Take same item | input "take chips" | Error message | Pass (Same as expected result) | |   
| 16 | Take another item  | input "take t-shirt" | Picked t-shirt, Count Battery remains the same and Add Score (+5), Total Score must be 20 | Pass (Same as expected result) | |    
| 17 | Drop item | input "drop item" | Dropped item | Pass (item was dropped no item listed in inventory) | |    
| 18 | Use item | input "use battery" | Energy + 1 | Pass (same as expected result | |   
| 19 | Update stats  | input "stats" | Stats updated with 1 energy recharge | Pass (same as expected result)  | |       
| 21 | Use item | input "use t-shirt" | Product cannot be use | Pass (same as expected result) | |  
| 20 | Test Winning Condition | go to engine room with 1 energy | No win message | Pass (same as expected result) | | 
| 21 | Test Winning Condition | go to engine room with 5 energy | Win Message end game | Pass (same expected result) | |     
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
1. Item issue. Other items are not showing
2. Take command issue. Item not storing in inventory
3. Back command issue. Error message not showing
4. Add score issue. It was adding score but it was not retaining
5. Add score issue. Score is always 0. 
6. Add score. player get method has an error
7. Count battery issue. Count was not incrementing
8. Winning condition not working. When going to the room the game is not ending
9. Use command issue. Items can be used but score is not adding
10. Use command issue. Showing other condition. 
## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*
1. Adding Enemies with different level of attacks and health. Can be added as Enemy class. 
2. Adding more conditions before winning the game. 
3. Adding multiple players rather than making one player play the game. 
4. Adding items that can be used as an attack or defence. 
5. Add more NPC to expand the story.