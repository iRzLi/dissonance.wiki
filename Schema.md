# Schema
## `users`
| column name | data type | details |
| --- | --- |  --- |
| id | integer | not null, primary key |
| username | string | not null, indexed |
| username_number | integer | not null, indexed |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on `[:username, :username_number]`, unique: true
* index on `:email`, unique: true
* index on `:session_token`, unique: true

## `servers`
| column name | data type | details |
| --- | --- |  --- |
| id | integer | not null, primary key |
| name | string | not null |
| join_link | string | not null, indexed, unique |
| server_type | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on `:join_link `, unique: true
* `:server_type`, inclusion: { in: ["private", "public"] }

## `servers_users`
| column name | data type | details |
| --- | --- |  --- |
| id | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key |
| user_role | string | not null |
| server_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `user_id` references `users`
* `server_id` references `servers`
* index on `:user_id`, unique: true
* index on `:server_id`, unique: true
* `:user_role`, inclusion: { in: ["admin", "member"] }

## `channels`
| column name | data type | details |
| --- | --- |  --- |
| id | integer | not null, primary key |
| name | string | not null |
| server_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `server_id` references `servers`
* index on `:server_id`
* index on `[:server_id, :name]`, unique: true

## `channels_posts`
| column name | data type | details |
| --- | --- |  --- |
| id | integer | not null, primary key |
| channel_id | integer | not null, indexed, foreign key |
| post_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `channel_id` references `channels`
* `post_id` references `posts`
* index on `:channel_id`
* index on `:post_id`

## `posts`
| column name | data type | details |
| --- | --- |  --- |
| id | integer | not null, primary key |
| user_id | integer | not null, primary key |
| channel_id | integer | not null, primary key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `user_id` references `users`
* `channel_id` references `channels`
* index on `:user_id`
* index on `:channel_id`

