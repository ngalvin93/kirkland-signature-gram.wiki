# Joins?


PROFILE = SELECT * POSTS from user x

FEED = SELECT * POSTS from all users


## `POSTS_LIKES` join

For getting the count. 

LIKES = POST BANANA123 shows COUNT(LIKE_ID where POST_ID = BANANA123)

## `USERS_POSTS` join

For feed

## `POSTS_COMMENTS` join

For comments under posts

# Tables

## `USERS` table

* user_id INTEGER PRIMARY KEY
* first_name STRING
* last_name STRING
* email STRING
* password STRING
* bio STRING
* date_created TIMESTAMP
* date_updated TIMESTAMP

## `POSTS` table

* post_id INTEGER PRIMARY
* user_id INTEGER FOREIGN
* image_path STRING
* caption STRING

## `COMMENTS` table

* post_id INTEGER FOREIGN
* comment_id INTEGER PRIMARY
* user_id INTEGER FOREIGN
* timestamp STRING
* comment_text STRING

## `LIKES` table

* like_id INTEGER PRIMARY AUTOINCREMENT
* post_id INTEGER FOREIGN
