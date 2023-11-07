# Postgres Database Schema

### `Users`
 |    column name     |   data type   |           details           |     
 |--------------------|---------------|-----------------------------|
 |     `user_id`      |    bigint     |  not null, primary key      |
 |     `username`     |    string     |  not null, indexed, unique  |             
 |      `email`       |    string     |  not null, indexed, unique  |
 |  `password_digest` |    string     |  not null                   |
 |   `session_token`  |    string     |  not null, indexed, unique  |
 |    `created_at`    |   datetime    |  not null                   |
 |    `uploaded_at`   |   datetime    |  not null                   |
* **Index and Uniqueness On Username.**
* **Index and Uniqueness On Email.**
* **Index and Uniqueness On Session Token.**
* **Has One Cart.**
* **Has Many Lists.**
* **Has Many Reviews.**
* **Has Many Comments.**

### `Items`
 |    column name     |   data type   |           details           |     
 |--------------------|---------------|-----------------------------|
 |        `id`        |    bigint     |  not null, primary key      |
 |       `name`       |    string     |  not null, indexed          |             
 |       `cost`       |    float      |  not null                   |
 |     `category`     |    string     |                             |   
 |      `stock`       |    int        |  not null                   |
 |    `created_at`    |   datetime    |  not null                   |
 |    `uploaded_at`   |   datetime    |  not null                   |
* **Has Many Reviews.**
* **Has Many Comments.**
* **Belongs To Cart.** 

### `Carts`
 |    column name     |   data type   |           details           |     
 |--------------------|---------------|-----------------------------|
 |        `id`        |    bigint     |  not null, primary key      |
 |       `user_id`    |    bigint     |  not null, indexed          |             
 |       `item_id`    |    bigint     |  not null, indexed          |
 |    `created_at`    |   datetime    |  not null                   |
 |    `uploaded_at`   |   datetime    |  not null                   |
* **Belongs To User.**
* **Has Many Items.**

### `Reviews`
 |    column name     |   data type   |           details           |     
 |--------------------|---------------|-----------------------------|
 |        `id`        |    bigint     |  not null, primary key      |
 |       `body`       |    text       |  not null                   |      
 |      `ratings`     |     int       |  not null                   |
 |      `user_id`     |    bigint     |  not null, indexed          |             
 |      `item_id`     |    bigint     |  not null, indexed          |
 |    `created_at`    |   datetime    |  not null                   |
 |    `uploaded_at`   |   datetime    |  not null                   |

* **Belongs To Users.**
* **Belongs To Items.**



