## Running locally

Run the node server locally

```
npm run dev
```

## Prisma

Pushing a new schema for testing which will also regenerate Prisma but will NOT generate a migration.

```
npx prisma db push
```

Generating a new migration

```
npx prisma migrate dev --name <name>
```