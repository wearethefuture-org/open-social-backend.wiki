This document may be helpful for you :+1: https://docs.google.com/document/d/1iJJLjhveTuB3IbZ7GvjXZ6YAV1mWfrw58ZqD8kn737M/edit

1. Clone backend repository https://github.com/wearethefuture-org/open-social-backend.git

2. Create new branch "your-name" from "dev" branch. Check out to your branch.

3. Install yarn https://classic.yarnpkg.com/ru/docs/install/#debian-stable

4. Execute command "yarn install" in the root of cloned project

5. Install service https://www.postgresql.org/download/ **OR** install docker and docker-compose https://dker.ru/docs/docker-compose/install-compose/ and set up postgresql by docker-compose.yml inside project
second way is better but maybe hardest.

6. Install pg admin https://www.pgadmin.org/download/ and try connect to your database which was set up on previous step. npx sequelize-cli db:migrate

7. Check if configurations in src/db/config.json related to configurations with which you set up database.

8. Execute migrations by command npm run db:migrate OR npx sequelize-cli db:migrate

9. Check if new tables were created from migrations /src/db/migrations by pgadmin.

10. Copy new file from example.env to file with name .env. It will be your config file for local environment. Check whis logic inside /src/services/env/index.ts
