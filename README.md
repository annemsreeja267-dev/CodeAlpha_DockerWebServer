# CodeAlpha Project 4: Web Server with Docker

A static webpage served by Nginx inside a Docker container.

## Overview

`index.html` contains the webpage. The `Dockerfile` starts from the lightweight Nginx image and copies the page into Nginx's web root. Docker maps port `8080` on the computer to port `80` in the container.

## Project structure

```text
.
├── .github/workflows/docker.yml  # Builds the image and checks the webpage
├── Dockerfile                    # Nginx container instructions
├── index.html                    # Webpage content
└── README.md
```

## Technology stack

- Docker Desktop / Docker Engine
- Nginx Alpine image
- HTML
- GitHub Actions for automated image build and response check

## Run locally

Make sure Docker Desktop is running, then run these commands from the project folder:

```powershell
docker build -t my-webserver .
docker run -d --name my-website -p 8080:80 my-webserver
```

Open [http://localhost:8080](http://localhost:8080). The page should show **Hello from Docker!**.

## Container commands

```powershell
docker ps                    # Show running containers
docker logs my-website       # View web server logs
docker stop my-website       # Stop the container
docker start my-website      # Start it again
```

## Continuous integration

The workflow at `.github/workflows/docker.yml` runs on pushes and pull requests to `main`. It builds the Docker image, starts a container, and checks that the web server responds. Check the **Actions** tab in GitHub for the result.
