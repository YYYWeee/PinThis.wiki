## Boards

### Create Board 
As an authenticated user, I want to be able to create boards 
* When I go to /new-board, I should be able to create a board and give it a name 
* 	* I should be able to add pins to my board 
### View Board
As an authenticated user, I want to be able to view my boards 
* When I navigate to /username
* 	I should be able to see all the boards I have created or am a collaborator on 
* When I navigate to /username/boardid
* 	* I should be able to see all the details about the board 
* * 	I should be able to see all the pins that I have pinned to the board 
* * 	I should be able to edit or delete pins that I have pinned to the board 
### Update Board 
As an authenticated user, I want to be able to edit my boards 
* When I navigate to /username 
* 	* I should be able to edit the name, description, and collaborators on the board 

### Delete Board 
As an authenticated user, I want to be able to delete my boards 
* When I navigate to /username 
* 	* I should be able to click on a button that deletes my board 
