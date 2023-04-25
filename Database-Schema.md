
![image](https://user-images.githubusercontent.com/67977179/234344986-7453832e-e6e3-46a4-a7a1-c1ccfa94a514.png)


## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| firstName   | string    | not null,                 |
| lastName    | string    | not null,                 |
| email       | string    | not null, indexed, unique |
| created_at  | datetime  | not null                  |

## `posts`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | string    | not null              |
| image       | string    |                       |
| user_id     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `user_id` references `users` table

## `comments`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| content       | string    | not null              |
| user_id       | integer   | not null, foreign key |
| post_id       | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `user_id` references `users` table
* `post_id` references `posts` table

## `education`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| school      | string    | not null              |
| zip_code    | integer   | not null              |
| city        | string    | not null              |
| user_id     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `user_id` references `users` table