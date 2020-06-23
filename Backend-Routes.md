# Backend Routes

## HTML
* `GET /` `StaticPagesController#root` - main HTML
 
## API Endpoints
### `users`
* `GET /api/users/:usersId` - show users information
* `POST /api/users` - sign up page

### `session`
* `POST /api/session` - sign in user
* `DELETE /api/session` - sign out user

### `post`
* `GET /api/posts` - get posts
* `GET /api/posts/:id` - show post, return post
* `POST /api/posts` - create a post
* `PATCH /api/posts/:id` - update a post
* `DELETE /api/posts/:id` - delete a post

### `comments`
* `GET /api/comment/:postid` - show the comment
* `POST /api/comments/` - create a comment, only can create a comment with logged in
* `PATCH /api/comments/` - edit a comment, only the user who created the comment can edit
* `DELETE /api/comments/:id` - delete a post, only the user who edited the comment can delete

### `likes`
* `POST /api/likes` -like a post
* `DELETE /api/likes/:id` - unlike a post

### `follows`
* `POST /api/follows` -follow a user
* `DELETE /api/follows/:id` - unfollow a user