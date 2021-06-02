![borkdata](https://user-images.githubusercontent.com/73197963/120436560-10ff5880-c34d-11eb-9032-c48dcec466c3.PNG)


# **Database Schema**

### `owners`

| column name       | data type      | details                   |
|-------------------|----------------|---------------------------|
| `id`              | integer        | not null, primary key     |
| `firstname`       | string(50)     | not null                  |
| `lastname`        | string(50)     | not null                  |
| `address`         | string(255)    | not null, unique          |
| `email`           | string(50)     | not null, unique          |
| `hashed_password` | string binary  | not null                  |
| `avatar`          | string(360)    |                           |
| `bio`             | text           |                           |
| `created_at`      | datetime       | not null                  |
| `updated_at`      | datetime       | not null                  |

- A `owner` **hasMany** `messages`
- A `owner` **hasMany** `chats`
- A `owner` **hasOne** `pet`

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

- `owner_id` references `owners(id)`
- A `pet` **belongsTo** `owner`

### `chats`

| column name      | data type       | details                  |
|------------------|-----------------|--------------------------|
| `id`             | integer         | not null, primary key    |
| `name`           | string(25)      | not null                 |
| `created_at`     | datetime        | not null                 |
| `updated_at`     | datetime        | not null                 |

- A `chat` **hasMany** `owners`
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

- `user_id` references `owners(id)`
- `chat_id` references `chat(id)`
- A `message` **belongsTo** a `owner`
- A `message` **belongsTo** a `chat`

### `userChat`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `user_id`      | integer   | not null, foreign key          |
| `chat_id`      | integer   | not null, foreign key          |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

- `user_id` references `owners(id)`
- `chat_id` references `chats(id)`

# API Routes
- This web app uses the following API routes to dynamically update the page.

### `users`
* GET /api/users/:id - User Profile
* POST /api/users - Sign Up

### `session`
* POST /api/session - Log In
* DELETE /api/session - Log Out

### `chats`
* GET /api/chats/ - fetch all subscribed chats
* POST /api/chats/ - Create a chat

### `messages`
* GET /api/messages - Fetch all messages
* POST /api/messages - Create a message
* PATCH /api/messages - Edit a message
* DELETE /api/messages/:id - Delete a message
