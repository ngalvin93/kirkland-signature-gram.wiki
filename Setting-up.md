# Create the database
```
psql
CREATE DATABASE gram;
```

# Migrate

```
ngx knex migrate:latest
```

# Seed the database
Mock data from https://next.json-generator.com/ or https://mockaroo.com
```
ngx knex seed:run
```