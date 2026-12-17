## Run with Compose

- **`docker compose up -d`**: Builds and starts all services in the background.
- **`docker compose ps`**: Lists the status of running containers and their exposed ports.
- **`docker compose logs -f`**: Streams live logs from the services for debugging.
- **`docker compose down`**: Stops and removes the containers and networks while keeping volumes (data persists).
- **`docker compose down -v`**: Stops and removes containers, networks, **and** deletes the data volumes (full cleanup, data is lost).
## Run with Docker

Build the container image:
```bash
docker build -t notes-api:0.3.0 .
```

Run the container in detached mode on port 8000:
```bash
docker run -d --name notes-api -p 8000:8000 notes-api:0.3.0
```

Inspect container logs:
```bash
docker logs -f notes-api
```

Stop and remove the running container:
```bash
docker stop notes-api && docker rm notes-api
```
