# Queries


PROFILE = SELECT * POSTS from user x

Home page feed, posts from all users:

FEED = SELECT * POSTS from all users


## Likes count

For getting the count. Maybe not a `POSTS_LIKES` join

SELECT COUNT(*) FROM "Like" WHERE "postId" = 5;

## Display posts for one user 

May not need `USERS_POSTS` join. Profile feeds, all posts from one user:

SELECT * FROM "Post" WHERE "userId" = 3 ~~~ ORDERBY created_at DESC

## Display comments under posts

May need `POSTS_COMMENTS` join. For comments under posts, it will be kind of like:

SELECT "User.userId.firstName", "comment" FROM "Comment" WHERE "postId" = 5 ~~~ ORDERBY created_at DESC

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
