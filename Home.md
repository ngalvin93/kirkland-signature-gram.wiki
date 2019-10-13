This Instagram clone by

# Technologies


| Objective                     | Technology |
|-------------------------------|------------|
| Runtime                       | Node       |
| App framework                 | Express    |
| Middleware: file upload       | Multer     |
| Middleware: authentication    | Passport   |
| Middleware: SQL query builder | Knex       |
| SQL database system           | PostgreSQL |
| Templating language           | Pug        |
| File storage                  | AWS        |
| Testing                       | Travis CI  |

# Resources

* https://mockaroo.com
* https://github.com/Vheissu/Open-Source-Database-Schemas/blob/master/vheissu-instagram-schema.md
* https://github.com/nethanelkohen/photoflow

# Routes

## GET `/`

## GET `/[user]/`

## GET `/login/`

## GET `/register/`

## POST `/register/`

## GET `/success/`

## GET `/error/`

## GET `/accounts/edit`

## POST `/accounts/edit`

## POST `/upload/`


# Data structures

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
* likes INTEGER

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

# File structure

* /
   * app.js
* /node_modules
* /routes/
   * index.js
   * users.js
* /models/
   * users.js
   * likes.js
   * comments.js
   * posts.js
* /config/
* /public/
* /public/assets/
* /db/ 
* /migrations/
* /seeds/
* /views/
   * index.pug
   * login.pug
   * upload.pug
   * error.pug
   * nav.pug

