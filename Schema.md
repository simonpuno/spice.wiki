# PostgreSQL Database Schema 

## **`users`**

| Column Name     | Datatype | Details                   |
|-----------------|----------|---------------------------|
| `id`              | integer  | primary key, not null     |
| `username`      | string   | not null, unique          |
| `password_digest` | string   | not null                  |
| `session_token`   | string   | not null, unique, indexed |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |
