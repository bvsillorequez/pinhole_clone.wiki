# **`user`**
| **column name**	|   **data type**	|   **details**	|   
|---	        |---	        |---	        |
| `id ` 	        |  integer 	        |  not null, primary key 	        |
| `username`      |  string 	        |  not null, indexed, unique 	        |
| `email`  	        |  string   	        | not null, indexed, unique  	        |
| `password_digest`  	        |  string 	        |  not null 	        |
| `session_token`  	        |  string 	        |  not null, indexed, unique 	        |
| `created_at`  	        |  datetime 	        |  not null 	        |
| `updated_at`  	        |  datetime 	        |  not null 	        |
* indexed on `username, unique true`
* indexed on `email, unique true`
* indexed on `session_token, unique true`

# **`post`**
| **column name**	|   **data type**	|   **details**	|   
|---	        |---	        |---	        |
| `id`  	        |  integer 	        |  not null, primary key 	        |
| `title`      |  string 	        |  not null 	        |
| `body`  	        |  text   	        |   	        |
| `user_id` 	        |  integer	        |  not null, indexed, unique, foreign key 	        |
| `created_at`  	        |  datetime 	        |  not null 	        |
| `updated_at`  	        |  datetime 	        |  not null 	        |
* indexed on `user_id, unique`


# **`comments`**
| **column name**	|   **data type**	|   **details**	|   
|---	        |---	        |---	        |
| `id ` 	        |  integer 	        |  not null, primary key 	        |
| `body`      |  string 	        |  not null	        |
| `parent_comment_id`  	        |  integer   	        |  not null, indexed, foreign key 	        |
| `post_id`  	        |  integer 	        |  not null, indexed, foreign key 	        |
| `user_id`  	        |  integer	        |  not null, indexed, foreign key 	        |
| `created_at`  	        |  datetime 	        |  not null 	        |
| `updated_at`  	        |  datetime 	        |  not null 	        |
* indexed on `parent_comment_id`
* indexed on `post_id`
* indexed on `user_id`

# **`follows`**
| **column name**	|   **data type**	|   **details**	|   
|---	        |---	        |---	        |
| `id ` 	        |  integer 	        |  not null, primary key 	        |
| `followers_id`      |  integer 	        |  not null, indexed, unique, foreign key	        |
| `followed_user_id`  	        |  integer   	        |  not null, indexed, unique, foreign key	        |
| `created_at`  	        |  datetime 	        |  not null 	        |
| `updated_at`  	        |  datetime 	        |  not null 	        |
* indexed on `followers_id, unique true`
* indexed on `followed_user_id, unique true`
* unique so a user can only follow or unfollow and not follow multiple times

# **`Likes`**
| **column name**	|   **data type**	|   **details**	|   
|---	        |---	        |---	        |
| `id ` 	        |  integer 	        |  not null, primary key 	        |
| `user_id`      |  integer 	        |  not null, indexed, unique, foreign key	        |
| `post_id`  	        |  integer   	        |  not null, indexed, unique, foreign key	        |
| `created_at`  	        |  datetime 	        |  not null 	        |
| `updated_at`  	        |  datetime 	        |  not null 	        |
* indexed on `user_id, unique`
* indexed on `post_id, unique`
* indexed on `[:post_id, :user_id], unique: true`
* make unique so the user can only like a post once