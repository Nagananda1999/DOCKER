# Dockerfile

A **Dockerfile** is a text document that contains all the commands a user could call on the command line to assemble an image. Docker can build images automatically by reading the instructions from a Dockerfile.

## 1. Basic Example

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

EXPOSE 5000

CMD ["python", "app.py"]
```

## 2. Common Instructions

| Instruction | Description |
|------------|-------------|
| `FROM` | Base image |
| `WORKDIR` | Set working directory |
| `COPY` | Copy files into container |
| `RUN` | Execute build commands |
| `ENV` | Set environment variables |
| `ARG` | Build-time variables |
| `EXPOSE` | Expose application port |
| `CMD` | Default startup command |
| `ENTRYPOINT` | Main executable |
| `USER` | Run as specific user |

## 3. CMD vs ENTRYPOINT vs ARG

These three instructions serve different purposes:

### 3.1 ARG

`ARG` defines variables that are available **only during image build time**.

```dockerfile
ARG APP_VERSION=1.0
RUN echo "Building version ${APP_VERSION}"
```

Build with a custom value:

```bash
docker build --build-arg APP_VERSION=2.0 -t my-app .
```

**Key points**

- Available only while building the image.
- Not available inside the running container unless copied to `ENV`.
- Useful for image versions, build options, and environment-specific builds.

### 3.2 CMD

`CMD` provides the **default command** that runs when a container starts.

```dockerfile
CMD ["python", "app.py"]
```

It can be overridden at runtime:

```bash
docker run <image> <command>
docker run my-app python test.py
```

**Key points**

- Defines default behavior.
- Easy to override.
- Typically used for application startup commands.

### 3.3 ENTRYPOINT

`ENTRYPOINT` defines the **main executable** for the container.

```dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
```

When running:

```bash
docker run my-app
```

Docker executes:

```bash
python app.py
```

If a user passes arguments:

```bash
docker run my-app test.py
```

Docker executes:

```bash
python test.py
```

**Key points**

- Makes the container behave like a dedicated executable.
- Runtime arguments **replace `CMD`** (if defined) and are **appended to `ENTRYPOINT`**. In the example above, `app.py` is dropped and `test.py` takes its place, while `python` stays.
- Harder to override (requires `--entrypoint`).

### 3.4 Quick Comparison

| Feature | ARG | CMD | ENTRYPOINT |
|---------|-----|-----|------------|
| Available during build | ✅ | ❌ | ❌ |
| Available at runtime | ❌ | ✅ | ✅ |
| Can be overridden easily | N/A | ✅ | ⚠️ With `--entrypoint` |
| Purpose | Build configuration | Default command | Main executable |

### Common Pattern

A common production pattern is to use **ENTRYPOINT** for the executable and **CMD** for default arguments.

```dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
```

This provides sensible defaults while allowing runtime customization.

## 4. Build & Run

### 4.1 Building an Image

The `docker build` command reads the Dockerfile and creates a Docker Image. The `.` at the end specifies the **build context** (the current directory), which contains the Dockerfile and application files.

```bash
docker build -t my-app .
```

Where:

- `docker build` → Builds an image from a Dockerfile.
- `-t my-app` → Assigns a name (tag) to the image.
- `.` → Uses the current directory as the build context.

Verify the image was created:

```bash
docker images
```

Example output:

```text
REPOSITORY   TAG       IMAGE ID
my-app       latest    a1b2c3d4e5f6
```

### 4.2 Using Tags

Tags help identify different versions of an image.

```bash
docker build -t my-app:v1.0 .
docker build -t my-app:latest .
```

View specific images:

```bash
docker images my-app
```

> **Note:** `:latest` is a moving target — it points to whatever was built/pushed most recently, so pin explicit tags (e.g. `v1.0`) for reproducible builds.

### 4.3 Using Build Arguments

If the Dockerfile contains `ARG` instructions, values can be supplied during build time.

Dockerfile:

```dockerfile
ARG APP_VERSION=1.0
```

Build command:

```bash
docker build \
  --build-arg APP_VERSION=2.0 \
  -t my-app:2.0 .
```

Build arguments are available only during image creation and are not automatically persisted in the running container.

### 4.4 Running a Container

Start a container from the image:

```bash
docker run -p 5000:5000 my-app
```

Where:

- `docker run` → Creates and starts a container.
- `-p 5000:5000` → Maps host port `5000` to container port `5000`.
- `my-app` → Image to run.

### 4.5 Running in Detached Mode

To run the container in the background:

```bash
docker run -d -p 5000:5000 --name my-app-container my-app
```

Where:

- `-d` → Detached (background) mode.
- `--name` → Assigns a friendly container name.

> **Note:** By default, `docker run` does not attach an interactive terminal (TTY) to the container. A shell such as `sh` exits immediately without it. Use `-it` for an interactive session, e.g. `docker run -it my-app sh`.

### 4.6 Passing Environment Variables

```bash
docker run \
  -e ENVIRONMENT=production \
  -p 5000:5000 \
  my-app
```

### 4.7 Viewing Running Containers

```bash
docker ps
```

View all containers (including stopped ones):

```bash
docker ps -a
```

### 4.8 Viewing Logs

```bash
docker logs my-app-container
```

Follow logs in real time:

```bash
docker logs -f my-app-container
```

### 4.9 Stopping and Removing Containers

Stop a container:

```bash
docker stop my-app-container
```

Remove a container:

```bash
docker rm my-app-container
```

### 4.10 Removing Images

```bash
docker rmi my-app:v1.0
```

### 4.11 Typical Workflow

```bash
# Build image
docker build -t my-app:v1.0 .

# Verify image
docker images

# Run container
docker run -d -p 5000:5000 --name my-app-container my-app:v1.0

# Check container status
docker ps

# View logs
docker logs -f my-app-container
```

**Flow:**

```text
Dockerfile
    ↓
docker build
    ↓
Docker Image
    ↓
docker run
    ↓
Docker Container
```

## 5. Best Practices

- Use lightweight base images.
- Combine `RUN` commands where possible.
- Use `.dockerignore`.
- Avoid running as root.
- Pin image versions.
- Use `ARG` for build-time configuration and `ENV` for runtime configuration.
- Prefer exec-form syntax (`["executable", "param"]`) for `CMD` and `ENTRYPOINT`.
- Keep images small and secure.

## 6. Output

Dockerfile → Docker Image → Docker Container

## 7. References

- https://docs.docker.com/build/concepts/dockerfile/