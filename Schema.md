

## **`Users`**
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`username`        | string    | not null, indexed, unique
`email`           | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique

--- 

## **`Channels`**
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`title`           | string    | not null
`description`     | text      | 
`private`         | boolean   | not null, default false
`is_direct`       | boolean   | not null
`private`         | boolean   | not null, default false
`creator_id`      | integer   | not null, indexed, foreign key

* Channel belongs to User
--- 

## **`Subscriptions`**
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`channel_id`      | integer   | not null, indexed, foreign key
`user_id`         | integer   | not null, indexed, foreign key

* Subscription belongs to Channel
* Subscription belongs to User

* [channel_id, user_id] unique
--- 

## **`Messages`**
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`body`            | text      | not null
`channel_id`      | integer   | not null, indexed, foreign key
`author_id`       | integer   | not null, indexed, foreign key

* Message belongs to Channel

* Message belongs to User
--- 


