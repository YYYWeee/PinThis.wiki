## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/` page(home page):
    * I would like to be able to enter my email, username,birthdate and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * After filling in gender, language in a pop-out window, I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/` page(home page):
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I want a clearly visible button that I can click after pressing either 'Log In' or 'Sign Up'. This button should allow me to browse the site as a guest without the need to sign up or log in.
  * After I pressed either 'Log In' or 'Sign Up' button:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying 'Get your next Idea'text and some random images.
      * So that I can easily log out to keep my information secure.

### User Profile

* As a logged-in user, I want to access my personal page by clicking on my profile picture located at the top-right corner of the page.
  * When I'm on my personal page:
    * I would like to see my photo, first name, last name, and username.
    * I would like to see 'share' and 'edit' buttons.
    * I would like to see all the boards where I'm an owner or a collaborator.


## Pins

### Viewing all pins

- As a logged in _or_ logged out user, I want to view all the most recent pins on the site as I scroll down.

  - When I am on the `/` page, click the `pinterest` logo _or_ the `Home` button on the `nav` bar.

- As a logged out user, when I hover a pin image,

  - the pin's color turns dark with the `Open` text on the center. When clicking it, I am redirected to the pin details page (`/pin/:pinId`).
  - On the bottom left of each pin in the list, I can click the destination link and redirected to external website.

- As a logged in user, when I hover a pin image,

  - the pin's color turns dark, when clicking it, I am redirected to the pin details page (`/pin/:pinId`).
  - On the top of each pin, there are boards dropdown list on the left and a `Save` button on the right. Selecting the board on the dropdown list will save the pin to the board. Clicking the `Save` button will save or unsave the pin to the board name showing on the left.
  - On the bottom left of each pin, I can click the destination link and redirected to external website.
  - If this pin is saved in my board, we can see a `pencil` button on the bottom next to the destination link, by clicking it I could edit this pin.

### Viewing a specific pin

- As a logged in _or_ logged out user, I want to view a specific pin and its associated info and comments.

  - When I am on the `/pin/:pinId` page.

- As a logged out user, I am able to view the brief info of the creator, pin image, title, description, destination link, hash tags and most recent `n` comments.

  - By clicking the destination link above the pin title, _or_ the `Visit` button, I am redirected to the external destination link.
  - By clicking `...` and selecting `See more from <creator name>` in the dropdown, _or_ clicking the creator section, I am redirected to the route `/:pincreator` and can see the creator profile page.
  - Clicking the pin image _or_ `Save` button _or_ selecting `Log in or sign up for more` in the `...` dropdown will pop up the login modal.
  - I couldn't create comments or read the full list of comments.

- As a logged in user, I am able to view the brief info of the creator, pin image, title, description, destination link, the full list of comments, and number of likes for the pin.

  - By clicking the destination link above the pin title, _or_ the pin title, _or_ the button showing the destination link on the bottom left of the pin image, I am redirected to the external destination website.
  - By clicking the creator section, I am redirected to the route `/:pincreator` and can view the creator profile page. I can click `Follow` to follow/unfollow the pin creator.
  - I can make new comments and add emojis to my comment for this pin.
  - I can click the `heart` symbol on the bottom right of the page to like/unlike this pin and the total number of likes is shown on the left of the symbol. (need another table?)
  - On the top right of the pin title, there are boards dropdown list and a `Save` button. Selecting the board on the dropdown list will save the pin to the board. Clicking the `Save` button will save or unsave the pin to the board name showing on the left. In the dropdown list of boards, I can click `Create board` to open up the modal to create board.

- As a logged in user, if I save this pin to my board, 3 extra features are enabled:
  1. I can click `...` and select `Edit Pin` to edit this pin.
  2. I can click `star` symbol to mark/unmark as favourite pin.
  3. There is a `Note to self` section between the pin description and comments section, where I can add private notes to remember my ideas about this pin.

### Creating pins

- As a logged out user, I cannot create pins.

- As a logged in user, I want to submit a form and populate information to create a new pin.

  - When I am on the `/pin-builder` page.

- There are 4 ways to create a new pin.

  1. On the nav bar on the top of every page, I can click the `Create` button.
  2. On the user profile page `/:username` -> `Saved` section where shows the list of my boards, I can click the `+` sign to show a dropdown list, in which I can click `Pin` to redirect to create a new pin.
  3. In the `all pins` board (`/:username/pins`), I can click the `+` sign to show a dropdown list, in which I can click `Pin` to redirect to create a new pin.
  4. In a specific board I own (`/:boardcreator/:boardname`), I can click the `+` button on the center of the footer, in which I can click `Pin` to redirect to create a new pin. The board selected for the new pin should be the board I am redirected from.

- The `/pin-builder` page should collect the following info: `title`, `creator` section, `description`, `alt text`, `image`, `destination link`. On the top left of the page, clicking the `Delete` button I can reset the form. On the top right of the page, there are boards dropdown list and a `Save` button. Selecting the board on the dropdown list will create the pin in the selected board. Clicking the `Save` button will publish the pin to the board name showing on the left. In the dropdown list of boards, I can click `Create board` to open up the modal to create board.

- When I click `Save` button on the top right, the form is submitted, the pin is created and a modal is prompted showing the text `Saved to <board name>` and the pin image. When I click `See it now` button on the bottom right of the modal, I am redirected to the `/pin/:pinId` page to view the new pin details I just create.

### Updating pins

- As a logged out user, I cannot edit the pin information.

- As a logged in user, I cannot edit the pin information if the pin is not saved in my boards.

- If I save this pin in my boards, there are 2 ways to open up the `edit the pin` modal:

  1. In the `all pins` board (`/:username/pins`) or a specific boad page (`/:boardcreator/:boardname`), where lists all the pins of the board, I can click the `pencil` button on the bottom right of the pin image.
  2. On the pin details page (`/pin/:pinId`), I can click `...` on the top and select `Edit Pin` to edit this pin.

- In the `edit the pin` modal,

  1. If I am not the creator of the pin (regardless of being the owner or a collaborator of the board), the modal contains `Board`, `Note to self`. On the bottom, there are a `Delete` button to delete the pin, a `Cancel` button to close the edit pin modal, and a `Save` button to save the changes to the pin and then close the modal.
  2. If I am the creator of the pin, the modal contains `Board`, `Title`, `Description`, `Website`, `alt text`, `Note to group`, `Comment permissions`. On the bottom, there are a `Delete` button to delete the pin, a `Cancel` button to close the edit pin modal, and a `Save` button to save the changes to the pin and then close the modal.

### Deleting pins

- As a logged out user, I cannot delete pins.

- As a logged in user, I cannot delete the pin if the pin is not saved in my boards.

- there are 2 ways to delete a pin.

  1. On the `Edit this Pin` modal, clicking the `Delete` button will delete this pin from the board it belongs to. ???
  2. In a specific board page (`/:boardcreator/:boardname`), click `Organise` button under the board title section. Clicking one or multiple pins and then the `trashcan` symbol on the bottom can delete one or more pins at once from this board.

- Note: Deleting a pin will only delete it from the board it belongs to. There might be duplicates pins still saved in other boards.

- If I am the creator of the pin, deleting this pin will also delete it from the `Created` section.




## Boards

### Create Board 
As an authenticated user, I want to be able to create boards. When I go to `/new-board`:
* I should be able to create a board and give it a name 
* 	 I should be able to add pins to my board 
### View Board
As an authenticated user, I want to be able to view my boards. 
* When I navigate to `/username`:
	* I should be able to see all the boards I have created or am a collaborator on 
* When I navigate to `/creator/board/:id` 
* I should be able to see all the details about the board 
* I should be able to see all the pins that I have pinned to the board 
* I should be able to edit or delete pins that I have pinned to the board 
### Update Board 
As an authenticated user, I want to be able to edit my boards. When I navigate to `/username` or `creator/board/:id`:
* 	I should be able to edit the name, description, and collaborators on the board 

### Delete Board
As an authenticated user, I want to be able to delete my boards. When I navigate to `/username` or `creator/board/:id`:
* 	 I should be able to click on a button that deletes my board 



## Comments

### View a comment
* As a site visitor or authenticated user, when viewing a pin's details, I want to see the comments posted for that pin. Starting with the most recent.
* The comment list has a heading "comments" before the list of comments no matter the comment list is empty or not.
* If there's no comment had been created, there is a text below the heading "No comments yet! Add one to start the conversation."
* If there are comments had been created, in the bottom show the comment count.
* If the review count is 1, it should show "1 Comment" (not "1 Comments").


### Create a comment
* As an authenticated user, I want to create a comment about that pin.
* As an authenticated user, in the detailed pin page, there is a section for me to submit my comment. The section look like profile picture on the left, and input box, and then submit button.
* The input box should show a placeholder "Add a comment".
* As an authenticated user, when I successfully create a comment, I want to see the comment immediately.
* When the comment is successfully created, the newly created comment should show up at the top of the comments list.
* If the current user is NOT logged-in and they are viewing a pin's detail page, the create comment section should be hidden.

### Update a comment
* As an authenticated user, I want to be able to update a comment I left.
* Click on the `...` there are `Edit` and `Delete` option for user.
*  As an authenticated user, when I click on `Edit`, pre-populated with the values stored in the database for the comment that was clicked.
* When the updated comment submission is successful, the pin detail page should display the updated comment. No refresh should be necessary.

### Delete a comment
* As an authenticated user, I want to delete a comment I created.
* Click on the `...` there are `Edit` and `Delete` option for user.
*  As an authenticated user, when I click on `Delete` , the comment should be removed from the comment list in the pin detail page.



## Favorites
### View all favorited pins
* As an authenticated user(owner of the board or collaborator of the board ), when I navigate to (`/:username/boardname`),I am able to use filter function to filter my favorited pins on the board

* Filter function only available when there is a favorite pin exists, otherwise it should be hidden.

* Note: As an authenticated user, when I navigate to (`/:username/pins`), I can see all my pins, but there is no filter my favorited pins function.


### Favorite a pin
* As an authenticated user(owner of the board or collaborator of the board), when I navigate to (`/:username/boardname`),I am able to favorite any pin in the board by clicking on ☆, and then it turns to ★ .

* As an authenticated user, when I navigate to (`/:username/pins`), I can see all my pins, and I am able to favorite any pin in by clicking on ☆, and then it turns to ★ .

* Note: Favorite a pin function is not available in pin detail page (`pin/:pinId/`)


### Unfavorite a pin
* As an authenticated user (owner of the board or collaborator of the board), when I navigate to (`/:username/boardname`), I am able to unfavorite a pin that I favorited it before by clicking on ★, and then it turns to ☆ .

* As an authenticated user, when I navigate to (`/:username/pins`), I can see all my pins, and I am able to unfavorite any pin that I favorited it before by clicking on ★, and then it turns to ☆ .
