Welcome to the kirkland-signature-gram wiki!

# Routes

## /

## /login/

## /register/

## /success/

## /error/

## /[user]/

## /accounts/edit

## /accounts/password/change

## /postgram/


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
** app.js
* /node_modules
* /routes/
* /models/
** users.js
** likes.js
** comments.js
** posts.js
* /config/
* /public/
* /db/
* /migrations/
* /seeds/
* /templates/
