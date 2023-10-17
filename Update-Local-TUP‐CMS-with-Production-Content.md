## Steps

### Download Remote Database

⚠️ Not documented yet. (Basically, use Jenkins.)

### Download Remote Media

⚠️ Not documented yet. (Basically, get it from TUP dev server.)

### Update Local Database

1. In `docker-compose.dev.yml`, within `services:` `postgres:` `volumes:` add a new volume:
    ```
      - ./src/data:/var/tmp/data
    ```
2. Create a directory for syncing backup data to container:
    ```
    apps/tup-cms/src/data
    ```
3. Copy dabatase backup to that directory e.g.
    ```
    cp ~/Desktop/tup-cms-backup/20231013/tup_cms_prod.dump apps/tup-cms/src/data/tup_cms_prod.dump
    ```
4. Stop `tup_cms` container e.g.
    ```
    npx nx down tup-cms
    ```
    or via Docker Desktop UI.
5. Enter `tup_cms_postgres` container e.g.
    ```
    docker exec -it tup_cms_postgres /bin/bash
    ```
6. From the container, enter database via:
    ```
    psql --username postgresadmin --dbname postgres
    ```
7. In the database, run these commands:
    ```
    drop database taccsite;
    CREATE ROLE tup_cms_prod;
    CREATE DATABASE taccsite;
    \q
    ```
8. Outside the database, but still in the container, Run these commands:
    ```
    pg_restore --username postgresadmin --dbname taccsite /var/tmp/data/tup_cms_prod.dump
    ```
9. Exit `tup_cms_postgres` container e.g.
    ```
    exit
    ```
10. Start `tup_cms` container.
    ```
    npx nx serve tup-cms
    ```
    or via Docker Desktop UI.

### Update Local Media

⚠️ Not documented yet.