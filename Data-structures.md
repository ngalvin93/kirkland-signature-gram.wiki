# Queries

## Home page feed

Posts from all users:

```
SELECT * FROM "Post" ORDER BY created_at;
```

## Post page: Likes count

For getting the count. Maybe not a `POSTS_LIKES` join

```
SELECT COUNT(*) FROM "Like" WHERE "postId" = 5;
```

## Profile page: display posts for one user 

May not need `USERS_POSTS` join. Profile feeds, all posts from one user:

```
SELECT * FROM "Post" WHERE "userId" = 3 ORDER BY created_at;
```

## Post page: Display comments under posts: USERS_COMMENTS join

For comments under posts, it will be kind of like:

```
SELECT "[User.userId.firstName]", "comment" FROM "Comment" WHERE "postId" = 5 ORDER BY created_at;
```

# Schemata

## `USERS` table

| COLUMN NAME  | DATA TYPE | ATTRIBUTES            |
|--------------|-----------|-----------------------|
| `user_id`      | integer   | not null, primary key |
| `first_name`   | string    | not null              |
| `last_name`    | string    | not null              |
| `email`        | string    | not null, unique      |
| `password`     | string    | not null, unique      |
| `bio`          | string    | not null              |
| `date_created` | timestamp | not null              |
| `date_updated` | timestamp | not null              |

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
