![borkdata](https://user-images.githubusercontent.com/73197963/120519430-9b24dc80-c3a0-11eb-8cc1-e2942899030b.PNG)


# **Database Schema**

### `users`

| column name       | data type      | details                   |
|-------------------|----------------|---------------------------|
| `id`              | integer        | not null, primary key     |
| `firstname`       | string(50)     | not null                  |
| `lastname`        | string(50)     | not null                  |
| `address`         | string(255)    | not null, unique          |
| `email`           | string(50)     | not null, unique          |
| `hashed_password` | string binary  | not null                  |
| `avatar`          | string(360)    |                           |
| `bio`             | text           | not null                  |
| `location`        | text           | not null                  |
| `created_at`      | datetime       | not null                  |
| `updated_at`      | datetime       | not null                  |

- A `user` **hasMany** `messages`
- A `user` **hasMany** `chats`
- A `user` **hasOne** `pet`

### `pets`

| column name       | data type      | details                   |
|-------------------|----------------|---------------------------|
| `id`              | integer        | not null, primary key     |
| `owner_id`        | integer        | not null, foreign key     |
| `name`            | string(50)     | not null                  |
| `image`           | string(360)    |                           |
| `bio`             | text           |                           |
| `age`             | integer        |                           |
| `created_at`      | datetime       | not null                  |
| `updated_at`      | datetime       | not null                  |

- `owner_id` references `users(id)`
- A `pet` **belongsTo** `user`

### `chats`

| column name      | data type       | details                  |
|------------------|-----------------|--------------------------|
| `id`             | integer         | not null, primary key    |
| `name`           | string(25)      | not null                 |
| `created_at`     | datetime        | not null                 |
| `updated_at`     | datetime        | not null                 |

- A `chat` **hasMany** `users`
- A `chat` **hasMany** `messages`

### `messages`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, foreign key          |
| `chat_id`     | integer   | not null, foreign key          |
| `body`        | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `user_id` references `users(id)`
- `chat_id` references `chat(id)`
- A `message` **belongsTo** a `user`
- A `message` **belongsTo** a `chat`

### `userChat`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `user_id`      | integer   | not null, foreign key          |
| `chat_id`      | integer   | not null, foreign key          |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

- `user_id` references `users(id)`
- `chat_id` references `chats(id)`

# API Routes
- This web app utilizes the following API routes in the back-end.
### `auth`
* GET /api/auth/ - Authenticate
* POST /api/auth/login - Log in
* POST /api/auth/signup - Sign up
* DELETE /api/auth/logout - Log Out

### `users`
* GET /:id - Get specific user 
* PATCH /:id - Edit user bio
* PATCH /pet - Edit user pet
* POST /api/users - Sign Up

### `all_users`
* GET /api/all_users/ - Get all user profile

### `chats`
* GET /api/chats/ - Get all subscribed chats
* POST /api/chats/ - Create a chat

### `messages`
* GET /api/messages/:chatId - Fetch all messages for given chat
* PATCH /api/messages/:messageId - Edit a specific message
* DELETE /api/messages/:messageId - Delete a message
