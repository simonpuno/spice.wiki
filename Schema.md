# PostgreSQL Database Schema 

## **`users`**

| Column Name     | Datatype | Details                     |
|-----------------|----------|-----------------------------|
| `id`             | integer  | primary key, not null, indexed       |
| `first_name`        | string   | not null |
| `last_name`        | string   | not null |
| `email`        | string   | not null, unique, indexed |
| `zip`        | integer   | not null |
| `birthday`        | date   |  |
| `password_digest` | string   | not null                    |
| `session_token`   | string   | not null, unique, indexed   |
| `created_at`      | datetime | not null                    |
| `updated_at`      | datetime | not null                    |

## **`businesses`**

| Column Name | Datatype | Details                        |
|-------------|----------|--------------------------------|
| `id`         | integer  | primary key, not null, indexed |
| `biz_name`    | string   | not null                       |
| `type_id`        | integer   | not null, indexed, foreign_key |
| `address`    | string   | not null                       |
| `city_id`        | string   | not null, indexed, foreign_key |
| `zip_code`        | integer   |  |
| `hours`       | string   | not null                       |
| `description` | text   |                                |
| `lat`        | float   |  |
| `lng`        | float   | |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |

* `Type` will refer to type of business (ex: sushi, burger, etc.). Indexed for faster lookup when using search functionality.
* `Rating` refers to star rating of restaurant. Not sure yet how I will use that integer to display stars on the screen. 
* Unsure about adding a column for reviews, but I don't think I need one. Reviews will be a separate table. 
* `Description` will be a description of the business (a bio).
* Average rating can be calculated using ActiveRecord association or SQL query. Does not need to be it's own column.

## **`reviews`** 

| Column Name | Datatype | Details                        |
|-------------|----------|--------------------------------|
| `id`          | integer  | primary key, not null, indexed |
| `content`    | text   | not null                       |
| `rating`      | integer  | not null                       |
| `user_id`     | integer  | not null, indexed, foreign key |
| `business_id` | integer  | not null, indexed, foreign key |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |

* `Content` will be the actual review content.
* `Rating` is the user's rating of the business. 
* `user_id` refers to user that wrote the review.
* `business_id` is the business for which the review was written. 

## **`types`** (of businesses)

| Column Name | Datatype | Details  |
|-------------|----------|----------|
| `id`       | integer | not null, primary key |
| `type`        | string   | not null |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

## **`business_types`** (joins table)

| Column Name | Datatype | Details  |
|-------------|----------|----------|
| `id`       | integer | not null, primary key |
| `business_id` | integer  | not null, foreign key |
| `type_id`     | integer  | not null, foreign key |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

* `business_id` and `type_id` will be foreign keys for joins table. `business_id` references `businesses` and `type_id` references `types`

## **`cities`**

| Column Name | Datatype | Details  |
|-------------|----------|----------|
| `id`       | integer | not null, primary key |
| `city` | string  | not null, unique|
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |