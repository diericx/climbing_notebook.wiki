This project is designed to run in a Docker Swarm environment behind a traefik proxy. Build the docker image and upload it to your preferred repository and then deploy the service using the `docker-compose.yml` file in the root of the project. There are some dependencies that will be detailed below.

#### Required Secrets

- `cn_staging_db_url`
  - A postgres url pointing to the staging db
- `cn_prod_db_url`
  - A postgres url pointing to the production db
- `cn_prod_aws_access_key_id`
  - AWS access key for SES and S3
- `cn_prod_aws_secret_access_key`
  - AWS secret access key

#### Required Networks

- `traefik`
- `postgres`

#### Running Migrations

Apply migration

```
docker run \
  --entrypoint npx \
  -e DATABASE_URL=<url> \
  climbingnotebook:master \
  prisma migrate deploy
```
