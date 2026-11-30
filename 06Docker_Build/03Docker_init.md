# Docker Init

`docker init` scaffolds Docker files for a project. It is a template generator, not an AI tool.

## What it creates

| File | Purpose |
|------|---------|
| `Dockerfile` | Build instructions for the image |
| `.dockerignore` | Files to keep out of the image |
| `compose.yaml` | Run the app (and its services) with Compose |
| `README.Docker.md` | Notes on how to build and run the project |

## Supported languages

Go, Python, Node.js, Rust, ASP.NET Core, Java, and more.

## Usage

```powershell
cd my-project
docker init
docker compose up --build
```

`docker init` asks a few questions (language, version, port, etc.) and then writes the files.

## Why use it

- Starting a new project with no Docker setup yet
- Gets good defaults out of the box:
  - Multi-stage builds
  - Non-root user
  - Slim base images

## When not to use it

- You already have a working Dockerfile
- Your project has unusual requirements. Write or edit the Dockerfile by hand.

## Key takeaway

Use `docker init` as a starting point, then review and adjust the generated files.
