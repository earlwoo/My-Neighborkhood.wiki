![borkdata](https://user-images.githubusercontent.com/73197963/120433640-7d785880-c349-11eb-81d0-579b68ba2bd1.PNG)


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
| `name`           | string(25)      | not null, unique         |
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

- `user_id` references `owners(id)`
- `chat_id` references `chat(id)`
- A `message` **belongsTo** a `user`
- A `message` **belongsTo** a `channel`

### `userChat`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `user_id`      | integer   | not null, foreign key          |
| `chat_id`      | integer   | not null, foreign key          |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

- `user_id` references `owners(id)`
- `chat_id` references `channels(id)`