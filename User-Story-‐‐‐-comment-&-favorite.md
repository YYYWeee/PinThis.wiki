
# User Stories

## Comments

### View a comment
* As a site visitor or authenticated user, when viewing a pin's details, I want to see the comments posted for that pin. Starting with the most recent.
* The comment list has a heading "comments" before the list of comments no matter the comment list is empty or not.
* If there's no comment had been created, there is a text below the heading "No comments yet! Add one to start the conversation."
* If there are comments had been created, in the bottom show the comment count.
* If the review count is 1, it should show "1 Comment" (not "1 Comments").
* (pending)Added to favorites by 2 others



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


<!-- text : Add to favorite by you??? -->
<!-- question: note to self in pin table??? -->
