# CodeAlpha Project 4: Web Server with Docker

A small static website served by Nginx inside a Docker container. The project demonstrates how to package web content as an image, run it locally, and check the HTTP response with GitHub Actions.

## Overview

The site contains a single HTML page with the message **Hello from Docker!**. The Dockerfile starts from the Nginx Alpine image and copies `index.html` into Nginx's document root. Docker publishes the container's port 80 as port 8080 on the host.

## Architecture

```text
Browser / HTTP client
        |
        | http://localhost:8080/
        v
Docker host port 8080
        |
        | port mapping 8080:80
        v
Nginx container (port 80)
        |
        v
/usr/share/nginx/html/index.html
```

The GitHub Actions workflow builds the image, starts a container, and requests the page over HTTP.

## Project structure

```text
.
├── .github/
│   └── workflows/
│       └── docker.yml   # Build and HTTP response check on GitHub Actions
├── Dockerfile           # Nginx image and static page copy
├── index.html           # Website content
└── README.md            # Project documentation
```

## Dataset organisation

This project has no dataset. Its only content input is the static `index.html` file, copied into the image during the Docker build. There is no data download, preprocessing, storage, or indexing step.

## Technical stack

- **Docker:** builds and runs the web server container
- **Nginx Alpine:** serves the static page
- **HTML:** page content
- **GitHub Actions:** builds the image and checks the HTTP response on pushes and pull requests to `main`

## Setup and execution

Install Docker Desktop (Windows/macOS) or Docker Engine (Linux), start it, then run these commands from the repository folder:

```powershell
docker build -t my-webserver .
docker run -d --name my-website -p 8080:80 my-webserver
```

Open [http://localhost:8080](http://localhost:8080). You should see **Hello from Docker!**.

Useful container commands:

```powershell
docker ps
docker logs my-website
docker stop my-website
docker start my-website
```

To remove the stopped container:

```powershell
docker rm my-website
```

If port 8080 is already in use, replace the host side of the port mapping, for example `-p 8081:80`, and visit `http://localhost:8081`.

## Query endpoint

The project does not expose a query API. Nginx serves the static page at:

- `GET /`
- `GET /index.html`

When running locally, use `http://localhost:8080/`. The response is HTML; there are no query parameters or JSON endpoints.

## Retrieval workflow

There is no application-level data retrieval workflow. A browser or HTTP client requests the root page, Docker forwards host port 8080 to container port 80, and Nginx returns the static `index.html` file for the browser to render.

## Testing

The workflow in `.github/workflows/docker.yml` runs on pushes and pull requests targeting `main`. It:

1. Checks out the repository.
2. Builds the Docker image.
3. Starts a container with port 8080 mapped to port 80.
4. Retries an HTTP request until the server responds successfully or the check times out.

For a manual check, open `http://localhost:8080` after starting the container, or run:

```powershell
curl.exe --fail http://localhost:8080/
```

The GitHub Actions **Actions** tab shows the workflow result for each run.

## Limitations

- The site is one static HTML page; it has no backend, database, or dynamic content.
- There is no dataset, search function, query API, or authentication.
- The local example uses plain HTTP and is intended for development and demonstration.
- The container publishes one port and is not configured for production traffic, TLS termination, or scaling.

## Future enhancements

- Add a Docker health check and verify the expected page text in CI.
- Add a Compose file for simpler startup and configuration.
- Add TLS through a reverse proxy for a network deployment.
- Expand the site or add a backend if dynamic content or an API is needed.
- Build and verify images for both amd64 and arm64 if multi-architecture delivery is required.

## Summary

This project packages a static HTML page in an Nginx Docker image, serves it at `http://localhost:8080/`, and uses GitHub Actions to build the image and check that the page responds over HTTP. Dataset organisation and data retrieval do not apply because the site serves a single static file.
