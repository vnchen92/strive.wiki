# Postgres Database Schema


## `users`


| column name | data type | details |
| :---         |     :---:      | :---          |
|  `id`  |  integer  |  not null, primary key |
|  `email`  |  string  | not null, indexed, unique  |
|  `first_name`  |  string  | not null |
|  `last_name`  |  string  | not null |
|  `profile_pic_url`  |  string  | |
|  `password_digest`  |  string  |  not null |
|  `session_token` |  string  | not null, indexed, unique  |
|  `created_at`  |  datetime  |  not null |
|  `updated_at`  |  datetime  | not null  |
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many posts`
- `has_many comments`
- `has_many kudos`
- `has_many follows`
- `has_many followers`


## `activities`


| column name | data type | details |
| :---         |     :---:      | :---          |
|  `id`  |  integer  |  not null, primary key |
|  `title`  |  string  | not null  |
|  `body`  |  string  |   |
|  `author_id`  |  integer  |  not null, indexed, foreign key |
|  `created_at`  |  datetime  | not null  |
|  `updated_at`  |  datetime  |  not null |
- `author_id` references `users`
- index on `author_id`
- `belongs_to author`
- `has_many kudos`
- `has_many comments`


## `comments`


| column name | data type | details |
| :---         |     :---:      | :---          |
|  `id`  |  integer  | not null, primary key  |
|  `body`  |  string  |  not null |
|  `user_id`  |  integer  | not null, indexed, foreign key  |
|  `activity_id`  |  integer  | not null, indexed, foriegn key  |
|  `created_at` |  datetime  | not null  |
|  `updated_at`  |  datetime  |  not null |
- `user_id` references `users`
- `activity_id` references `activities`
- index on `user_id`
- index on `activity_id`
- `belongs_to` user
- `belongs_to` activity


## `kudos`


| column name | data type | details |
| :---         |     :---:      | :---          |
|  `id`  |  integer  | not null, primary key  |
|  `liker_id`  |  integer  | not null, indexed, foreign key  |
|  `activity_id` |  integer  |  not null, indexed, foreign key |
|  `created_at`  |  datetime  | not null  |
|  `updated_at` |  datetime  |  not null |
- `liker_id` references `users`
- `activity_id` references `activities`
- index on `liker_id`
- index on `activity_id`
- `belongs_to` liker
- `belongs_to` activity


## `follows`


| column name | data type | details |
| :---         |     :---:      | :---          |
|  `id`  |  integer  |  not null, primary key |
|  `follower_id`  |  integer  |  not null, indexed, foreign key |
|  `follows_id`  |  integer  |  not null, indexed, foreign key |
|  `created_at`  |  datetime  |  not null |
|  `updated_at`  |  datetime  |  not null |
- `follower_id` references `users`
- `follows_id` references `users`
- index on `follwer_id`
- index on `follows_id`
- `belongs_to` follower
- `belongs_to` follow