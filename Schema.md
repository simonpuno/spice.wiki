# PostgreSQL Database Schema 

## **`users`**

| Column Name     | Datatype | Details                     |
|-----------------|----------|-----------------------------|
| `id`             | integer  | primary key, not null, indexed       |
| `username`        | string   | not null, unique, limit: 12 |
| `password_digest` | string   | not null                    |
| `session_token`   | string   | not null, unique, indexed   |
| `created_at`      | datetime | not null                    |
| `updated_at`      | datetime | not null                    |

## **`businesses`**

| Column Name | Datatype | Details                        |
|-------------|----------|--------------------------------|
| `id`         | integer  | primary key, not null, indexed |
| `biz_name`    | string   | not null                       |
| `type`        | string   | not null, indexed              |
| `address`    | string   | not null                       |
| `hours`       | string   | not null                       |
| `rating`      | integer  |                                |
| `description` | string   |                                |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |

* `Type` will refer to type of business (ex: sushi, burger, etc.). Indexed for faster lookup when using search functionality.
* `Rating` refers to star rating of restaurant. Not sure yet how I will use that integer to display stars on the screen. 
* Unsure about adding a column for reviews, but I don't think I need one. Reviews will be a separate table. 
* `Description` will be a description of the business (a bio).

## **`reviews`** 

| Column Name | Datatype | Details                        |
|-------------|----------|--------------------------------|
| `id`          | integer  | primary key, not null, indexed |
| `content`    | string   | not null                       |
| `rating`      | integer  | not null                       |
| `user_id`     | integer  | not null, indexed, foreign key |
| `business_id` | integer  | not null, indexed, foreign key |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |

* `Content` will be the actual review content.
* `Rating` is the user's rating of the business. 
* `user_id` refers to user that wrote the review.
* `business_id` is the business for which the review was written. 