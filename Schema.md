# Postgres Database Schema

### `Users`
 |    column name     |   data type   |            details        |     
 |--------------------|---------------|---------------------------|
 |     `user_id`      |    bigint     | not null, primary key     |
 |     `username`     |    string     | not null, indexed, unique |             
 |      `email`       |    string     | not null, indexed, unique |
 |  `password_digest` |    string     | not null                  |
 |   `session_token`  |    string     | not null, indexed, unique |
 |    `created_at     |    datetime   | not null                  |
 |    `uploaded_at    |    datetime   | not null                  |
* __Index and Uniqueness On Username.**
* **Index and Uniqueness On Email.**
* 

