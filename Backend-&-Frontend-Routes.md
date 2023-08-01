## Backend API Endpoints
### Authentication

1. GET `/api/auth/`: authenticates a user and return session user

2. POST `/api/auth/login`: login

3. GET `/api/auth/logout`: logout

4. POST `/api/auth/signup`: signup

5. GET `/api/auth/unauthorized`: return unauthorized error

### Users

1. GET `/api/users`: get all users

2. GET `/api/users/:userId`: get a single user info

### Pins

1. GET `/api/pins`: get all pins

2. GET `/api/pins/:pinId`: get one pin

3. POST `/api/pins`: create a new pin

4. PUT `/api/pins/:pinId`: update a pin

### Boards

1. GET `/api/boards`: get all current user's boards

2. GET `/api/boards/:boardId`: get one board

3. DELETE `/api/boards/:boardId`: delete a board by id 


### Comments

1. GET `/:pinId/comments`: get all comments of a single pin

2. POST `/:pinId/comments`: add a comment to a single pin

3. PUT `/:commentId`: update a comment to a single pin

4. DELETE `/:commentId`: delete a comment to a single pin

## Frontend Routes

1. `/`: Landing page

2. `/pins`: view all pins

3. `/pins/:pinId`: view one pin details

4. `/pin/pin-builder`: Create a new pin

5. `/:username`: user profile, view all boards and pins of this user (owner or collaborator)

6. `/:username/:boardName`: view a single board of the user, showing all the pins in the board

