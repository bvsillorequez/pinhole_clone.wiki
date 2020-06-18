# Backend Routes

## HTML
* `GET /` `StaticPagesController#root` - root HTML page with `<main id='root'></main>`
 
## API Endpoints
### `users`
* `GET /api/users` - returns the users information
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
* `GET /api/comment` - get comment
* `GET /api/comment/:postid` - show the comment
* `POST /api/comment/:user_id/` - create a comment, only can create a comment with logged in
* `PATCH /api/comment/:user_id/:postid` - edit a comment, only the user who created the comment can edit
* `DELETE /api/comment/:user_id/:postid` - delete a post, only the user who edited the comment can delete

### `likes`
* `POST /api/posts/:chirp_id/likes` -like a post
* `DELETE /api/posts/:chirp_id/likes` - unlike a post

### `follows`
* `POST /api/:followers_id/:followed_users_id/follows` -follow a user
* `DELETE /api/:followers_id/:followed_users_id/follows` - unfollow a user