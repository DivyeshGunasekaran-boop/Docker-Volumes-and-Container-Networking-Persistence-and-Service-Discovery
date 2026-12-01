# FeedBox volumes and networking starter

FeedBox is a minimal feedback collector with PostgreSQL (`db`), Express (`api`), and an Nginx-served frontend (`web`).

## Project structure

```text
├── server.js
├── Dockerfile
├── package.json
├── package-lock.json
├── docker-compose.yml
├── .env.example
└── client/
    ├── Dockerfile
    └── index.html
```

## Run the starter

```bash
cp .env.example .env
docker compose up --build
```

- API: http://localhost:5000/api/messages
- Frontend: http://localhost:3000

## Before changing anything

1. Open `docker-compose.yml` and trace how each service currently starts.
2. Identify where PostgreSQL writes data inside its container.
3. Check which services genuinely need to communicate with each other.
4. Notice which development behaviour should not belong in the main Compose file.

Use the assignment brief's expected behaviours as your completion checklist. Choose the required Compose configuration yourself.

Validate the final configuration with:

```bash
docker compose config -q
docker compose up --build
```

PostgreSQL data is stored in the Docker-managed `db_data` volume. The database is
available to the API on the backend network and is not published to a host port.

For development hot-reload, run the separate override file:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build
```

The override mounts the project into the API container and keeps the container's
`node_modules` in a separate volume. Nodemon restarts the API when `server.js`
changes.

Do not commit `.env` or `node_modules`.
