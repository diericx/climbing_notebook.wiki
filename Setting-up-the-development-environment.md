General steps:
- Code
- Node
- Postgres
- Prisma Schema
- AWS Credentials (optional)

## Code
```sh
$ git clone git@github.com:diericx/climbing_notebook.git
```

## Node
```sh
$ cd climbing_notebook
$ npm install
```

## Postgres
After you have a local postgres server running, create the database and user

```psql
CREATE ROLE climbingnotebook WITH PASSWORD 'password';
alter role climbingnotebook with login;
CREATE DATABASE cndb_development WITH OWNER=climbingnotebook;
\c cndb_development
CREATE EXTENSION citext;
```

Then in the `.env` file add this field:

```
DATABASE_URL="postgresql://climbingnotebook:password@localhost:5432/cndb_development?schema=public"
```

## Prisma

```sh
npx prisma db push
```

## AWS Credentials

There are some features that require AWS access keys, namely ECS (password reset emails) and S3 (image storage). You can make changes elsewhere without the need of a key, but if you want to work on these features you will need one.

For production use it is recommended to provide a key with very limited access, but for dev I would create a key that has full access to ECS and/or S3. Then add it to the `.env` file like so:

```
AWS_ACCESS_KEY_ID="..."
AWS_SECRET_ACCESS_KEY="..."
```