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

### Boards

1. GET `/api/boards`: get all current user's boards

2. GET `/api/boards/:boardId`: get one board

3. DELETE `/api/boards/:boardId`: delete a board by id 

## Frontend Routes
