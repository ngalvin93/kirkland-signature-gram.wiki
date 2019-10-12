Welcome to the kirkland-signature-gram wiki!

# Resources

* https://mockaroo.com
* https://github.com/Vheissu/Open-Source-Database-Schemas/blob/master/vheissu-instagram-schema.md
* https://github.com/nethanelkohen/photoflow

# Routes

## GET /

## GET /[user]/

## GET /login/

## GET /register/

## POST /register/

## GET /success/

## GET /error/

## GET /accounts/edit

## POST /accounts/edit

## POST /upload/


# Data structures

## USERS table
* user_id
* first_name
* last_name
* email
* password
* bio
* date_created 
* date_updated

## POSTS table
* post_id
* user_id
* image
* caption
* likes

## COMMENTS table
* post_id
* comment_id
* user_id
* timestamp
* comment_text

## LIKES table
* post_id
* user_id
* date_created

# File structure

* /
* * app.js
* /node_modules
* /routes/
* /models/
* * users.js
* * likes.js
* * comments.js
* * posts.js
* /config/
* /public/
* /db/
* /migrations/
* /seeds/
* /templates/
