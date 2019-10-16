# Joins?


PROFILE = SELECT * POSTS from user x

FEED = SELECT * POSTS from all users


## `POSTS_LIKES` join

—-> COUNT 

LIKES = POST BANANA123 shows COUNT(LIKE_ID where POST_ID = BANANA123)

## `USERS_POSTS` join

--> FEED

## `POSTS_COMMENTS` join

--> COMMENTS UNDER POSTS

# Tables

## `USERS` table

* user_id INTEGER PRIMARY KEY
* first_name STRING
* last_name STRING
* email STRING
* password STRING
* bio STRING
* date_created DATE?
* date_updated DATE?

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
* user_id INTEGER FOREIGN
* date_created DATE?
