# Routes

# HTML 
+ GET / StaticPagesController#root

# API Endpoints

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `users`
+ `GET /api/users` - returns the user information of posts feed and for the User Search feature
+ `POST /api/users` - sign up
+ `GET /api/users/:id` - user profile page

### `images`
+ `GET /api/posts` - returns relevant posts
+ `GET /api/posts/:id` - returns post
+ `POST /api/posts` - creates a post
+ `PATCH /api/posts/:id` - edit a post
+ `DELETE /api/posts/:id` - remove a post

### `likes`
+ POST `/api/posts/:post_id/likes` - like a post
+ DELETE `/api/posts/:post_id/likes` - unlike a post

### `comments`
+ POST `/api/posts/:post_id/comments` - comment on a post
+ DELETE `/api/posts/:post_id/comments` - delete a comment


# Frontend Routes

+ `/login`
+ `/signup`
+ `/feed` - user feed, homepage
+ `/users/:userId` - user profile
+ `/users/:userId/edit` - update user profile
+ `/posts/new` - create an image post
+ `/posts/:postId` - show individual image post
+ `/posts/:postId/edit` - update an image post


