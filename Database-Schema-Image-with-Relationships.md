![image](https://res.cloudinary.com/hansenguo/image/upload/v1660924648/TheGramme/Copy_of_TheGramme_2_ebygys.png)
![image](https://res.cloudinary.com/hansenguo/image/upload/v1660924651/TheGramme/Copy_of_TheGramme_3_ix0kcb.png)


  
  

  

  

## Users
column name | data type | details
-- | -- | --
id | integer | not null, primary key
username | string(100) | not null, unique
name | string(64) | not null
email | string(64) | not null , unique
hashedPassword | string | not null
profile_img | string(250) | nullable
website | string(250) | nullable
bio | string(150) | nullable
phone_number | integer | nullable
gender | string(50) | nullable
public | boolean | not null
createdAt | datetime | not null
updatedAt | datetime | not null

## Images
column name | data type | details
-- | -- | --
id | integer | not null, primary key
user_id | integer | not null
url | string(250) | not null
description | string(2200) | not null
alt_description | string(2200) | nullable
show_stats | boolean | not null
location | string(250) | nullable
created_at | datetime | not null
updated_at | datetime | not null

* `user_id` references the `users` table

## ImageLikes
column name | data type | details
-- | -- | --
id | integer | not null, primary key
user_id | integer | not null, foreign key
image_id | integer | not null, foreign key

* `user_id` references the `users` table
* `image_id` references the `image` table

## CommentsLikes
column name | data type | details
-- | -- | --
id | integer | not null, primary key
user_id | integer | not null, foreign key
comments_id | integer | not null, foreign key

* `user_id` references the `users` table
* `comments_id` references the `comments` table


## Comments
column name | data type | details
-- | -- | --
id | integer | not null, primary key
image_id | integer | not null, foreign key
user_id | integer | not null, foreign key
comment | string(1000) | not null
created_at | timestamp | not null
updated_at | timestamp | not null

* `image_id` references the `images` table
* `user_id` references the `users` table

## Following
column name | data type | details
-- | -- | --
id | integer | not null, primary key
user_id | integer | not null, foreign key
following_user_id | integer | not null, foreign key

* `user_id` references the `users` table
* `following_user_id` references the `users` table
