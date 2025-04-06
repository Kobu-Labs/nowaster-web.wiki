
# Running locally from published containers (**suggested**)
**WARNING!!!!** as of now due to limitations of nextjs env var bundling, the BACKEND_PORT and BACKEND_ADDRESS cannot be changed as its baked into the frontend container. The backend container must be available at localhost:4005/api, otherwise frontend will not be able to reach it.


We provide a way to run the application without the need to download the source code. The packages can be pulled from Github Container Registry via the following `docker-compose.yaml`

```yaml
services:
  postgres:
    image: postgres:15
    container_name: nowaster-db
    restart: unless-stopped
    env_file:
      - .env
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    ports:
      - "${POSTGRES_PORT}:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  backend:
    image: ghcr.io/kobu-labs/nowaster-web/backend:latest
    container_name: nowaster-backend
    depends_on:
      - postgres
      - migrator
    env_file:
      - .env
    ports:
      - "${BACKEND_PORT}:${BACKEND_PORT}"
    entrypoint: ["./axum-test"]

  frontend:
    image: ghcr.io/kobu-labs/nowaster-web/frontend:latest
    env_file:
      - .env
    container_name: nowaster-frontend
    depends_on:
      - backend
    ports:
      - "${FRONTEND_PORT}:3000"
    entrypoint: ["/bin/sh", "-c", "npm run start"]

  migrator:
    image: ghcr.io/kobu-labs/nowaster-web/backend:latest
    container_name: nowaster-migrator
    depends_on:
      - postgres
    working_dir: /app
    env_file:
      - .env
    entrypoint:
      [
        "/bin/sh",
        "-c",
        "sleep 5 && sqlx migrate run",
      ]

volumes:
  postgres_data:
```
This approach also spins up a postgres database. This database can, of course, be deleted from the docker compose and replaced with an external one. 

Environment variables still need to be supplied via a file, one can use `deploy/.env-example` and all service should run just fine.


# Running locally from source code (dockerized)
The application, both backend and frontend are fully dockerized. Furthermore, we provide a docker-compose file for easy deployment in `deploy/docker-compose.yaml`.
To run the application, first provide the necessary environment variables in a `.env` file in the located at `deploy/.env`. You can copy the `.env-template` file and fill in the necessary values.
After filling in the necessary values, you need to copy the *FRONTEND* section of the `.env` file to `next-frontend/.env`. This is a limitation of nextjs and the way it handles environment variables.

There is also `deploy/.env-example` file that can be used as a reference for a typical, locally run setup. However, don't forget to copy the *FRONTEND* section to `next-frontend/.env` file.

After setting up the environment variables, you can run the application by running the following command in the `deploy` directory:

```bash
docker compose up -d
```
