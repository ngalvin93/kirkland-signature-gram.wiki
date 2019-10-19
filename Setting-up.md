# Create the database
```
psql
```

CREATE DATABASE gram

# Migrate

```
ngx knex migrate:latest
```

# Seed the database
```
ngx knex seed:run
```