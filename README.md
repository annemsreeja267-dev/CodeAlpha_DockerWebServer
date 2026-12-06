# CodeAlpha_DockerWebServer
TASK-4(WEB SERVER USING DOCKER)
# Docker Web Server

A simple Nginx web server running in a Docker container.

## Run locally

```powershell
docker build -t my-webserver .
docker run -d --name my-website -p 8080:80 my-webserver
```

Open `http://localhost:8080` in a browser. To check the container, run `docker ps`.

## GitHub Actions

The workflow in `.github/workflows/docker.yml` builds the Docker image and checks that the web server responds on pushes and pull requests to `main`.
