<img width="963" alt="Screenshot 2023-05-03 at 7 19 07 PM" src="https://user-images.githubusercontent.com/118479307/236071772-6eb660ce-ce30-4e2d-9246-c17f23a1d1e2.png">

# **Database Schema**

## `users`

| column name | data type | details                   |
|------------------|-----------|---------------------------|
| id               | integer   | not null, primary key     |
| first_name       | string    | not null,                 |
| last_name        | string    | not null                  |
| username         | string    | not null, unique          |
| email            | string    | not null, unique          |
| hashed_password  | string    | not null,                 |
| bio              | string    | not null,                 |
| profile_image    | string    | not null,                 |

## `songs`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| artist      | integer   | not null              |
| aws_song_url| string    | not null              |
| uploader_id | integer   | not null, foreign Key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `uploader_id` references `users` table

## `playlists`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | string    | not null, foreign Key |
| name          | integer   | not null              |
| playlist_image| integer   | not null              |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `user_id` references `users` table

## `playlist_songs`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| song_id       | integer   | not null, foreign key          |
| Playlist_id   | integer   | not null, foreign key          |

* `song_id` references `songs` table
* `playlist_id` references `playlists` table


## `song_likes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| song_id       | integer   | not null, foreign key          |
| user_id       | integer   | not null, foreign key          |



* `user_id` references `users` table
* `song_id` references `songs` table
* `song_id` and `user_id` are unique combinations 
