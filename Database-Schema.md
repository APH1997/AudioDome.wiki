<img width="963" alt="Screenshot 2023-05-03 at 7 19 07 PM" src="https://user-images.githubusercontent.com/118479307/236071772-6eb660ce-ce30-4e2d-9246-c17f23a1d1e2.png">

* Foreign keys on Song_Likes are unique combinations
* Foreign keys on Playlist_Songs are unique combinations

# **Database Schema**

## `users`

| column name | data type | details                   |
|------------------|-----------|---------------------------|
| id               | integer   | not null, primary key     |
| first_name       | string    | not null,                 |
| last_name        | string    | not null, indexed, unique |
| username         | string    | not null,                 |
| email            | string    | not null, indexed, unique |
| hashed_password  | string    | not null,                 |

## `songs`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | string    | not null              |
| userId      | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `userId` references `users` table

## `playlists`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| content       | string    | not null              |
| userId        | integer   | not null, foreign key |
| fauxCommentId | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `userId` references `users` table
* `fauxCommentId` references `fauxcomments` table

## `playlist_songs`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, indexed, foreign key |
| fauxTweetId   | integer   | indexed, foreign key           |
| fauxCommentId | integer   | indexed, foreign key           |

## `song_likes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, indexed, foreign key |
| fauxTweetId   | integer   | indexed, foreign key           |
| fauxCommentId | integer   | indexed, foreign key           |



* `userId` references `users` table
* `fauxTweetId` references `fauxtweets` table
* `fauxCommentId` references `fauxcomments` table