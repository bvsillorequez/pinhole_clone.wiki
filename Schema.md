# **`users`**
| **column name**	|   **data type**	|   **details**	|   
|---	        |---	        |---	        |
| `id ` 	        |  integer 	        |  not null, primary key 	        |
| `username`      |  string 	        |  not null, indexed, unique 	        |
| `email`  	        |  string   	        | not null, indexed, unique  	        |
| `password_digest`  	        |  string 	        |  not null 	        |
| `session_token`  	        |  string 	        |  not null, indexed, unique 	        |
| `created_at`  	        |  datetime 	        |  not null 	        |
| `updated_at`  	        |  datetime 	        |  not null 	        |
* indexed on `:username, unique: true`
* indexed on `:email, unique: true`
* indexed on `:session_token, unique: true`

# **`posts`**
| **column name**	|   **data type**	|   **details**	|   
|---	        |---	        |---	        |
| `id`  	        |  integer 	        |  not null, primary key 	        |
| `title`      |  string 	        |  not null 	        |
| `body`  	        |  text   	        |   	        |
| `user_id` 	        |  integer	        |  not null, indexed, foreign key 	        |
| `created_at`  	        |  datetime 	        |  not null 	        |
| `updated_at`  	        |  datetime 	        |  not null 	        |
* indexed on `:user_id`
* `:user_id` from `users` table

# **`comments`**
| **column name**	|   **data type**	|   **details**	|   
|---	        |---	        |---	        |
| `id ` 	        |  integer 	        |  not null, primary key 	        |
| `body`      |  string 	        |  not null	        |
| `parent_comment_id`  	        |  integer   	        |  indexed, foreign key 	        |
| `post_id`  	        |  integer 	        |  not null, indexed, foreign key 	        |
| `user_id`  	        |  integer	        |  not null, indexed, foreign key 	        |
| `created_at`  	        |  datetime 	        |  not null 	        |
| `updated_at`  	        |  datetime 	        |  not null 	        |
* indexed on `:parent_comment_id`
* indexed on `:post_id`
* indexed on `:user_id`
* `:post_id` from `posts` table, `:user_id` from `users` table

# **`follows`**
| **column name**	|   **data type**	|   **details**	|   
|---	        |---	        |---	        |
| `id ` 	        |  integer 	        |  not null, primary key 	        |
| `followers_id`      |  integer 	        |  not null, indexed, unique, foreign key	        |
| `followed_user_id`  	        |  integer   	        |  not null, indexed, unique, foreign key	        |
| `created_at`  	        |  datetime 	        |  not null 	        |
| `updated_at`  	        |  datetime 	        |  not null 	        |
* indexed on `[:followers_id, :followed_user_id], unique: true`
* `:followers_user_id` and `:followers_id` from `users` table


# **`Likes`**
| **column name**	|   **data type**	|   **details**	|   
|---	        |---	        |---	        |
| `id ` 	        |  integer 	        |  not null, primary key 	        |
| `user_id`      |  integer 	        |  not null, indexed, unique, foreign key	        |
| `post_id`  	        |  integer   	        |  not null, indexed, unique, foreign key	        |
| `created_at`  	        |  datetime 	        |  not null 	        |
| `updated_at`  	        |  datetime 	        |  not null 	        |
* indexed on `:user_id, unique: true`
* indexed on `:post_id, unique: true`
* indexed on `[:post_id, :user_id], unique: true`
* `post_id` from `posts` table
* `user_id` from `users` table