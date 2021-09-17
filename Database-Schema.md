## 1. users
| Column Name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `nickname`        | string    |                           |
| `avatar`          | string    |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | notnull                   |
## 2. servers
## 3. channels
## 4. comments 
