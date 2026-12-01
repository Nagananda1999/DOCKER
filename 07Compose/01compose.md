# Docker Compose

Compose defines a multi-container application in one `compose.yaml` and runs the whole thing with a single command, instead of a pile of `docker run` commands.

```bash
docker compose up
```

| CLI | Status |
|---|---|
| `docker-compose` (with hyphen) | Old standalone v1 CLI, end of life |
| `docker compose` (with space) | Current CLI plugin, use this |

## 1. The example app: Voting App

| Service | Image | Role | Port (host:container) |
|---|---|---|---|
| `vote` | `voting-app` | Front end, where users vote | `5000:80` |
| `redis` | `redis` | Data layer, in-memory store for new votes | none |
| `worker` | `worker` | Back end, moves votes from redis to db | none |
| `db` | `postgres:14` | Data layer, permanent storage | none |
| `result` | `result-app` | Front end, shows results | `5001:80` |

Flow: `vote` → `redis` → `worker` → `db` → `result`.

## 2. Without Compose: `docker run`

```bash
# 1. Data layer
docker run -d --name=redis redis
docker run -d --name=db postgres:14

# 2. Front end (web server listens on 80, published on the host)
docker run -d --name=vote -p 5000:80 voting-app
docker run -d --name=result -p 5001:80 result-app

# 3. Back end
docker run -d --name=worker worker
```

Problem: the containers don't know about each other. `vote` can't find `redis`.

### 2.1 `--link` (legacy)

```bash
docker run -d --name=vote --link=redis -p 5000:80 voting-app
```

`--link` adds an entry to the `vote` container's `/etc/hosts` pointing `redis` at the redis container's internal IP. It is deprecated.

### 2.2 User-defined network (modern way)

Containers on the same user-defined network resolve each other by container name automatically.

```bash
docker network create vote-app
```

Compose does this for you. It creates a default network for each project, and services reach each other by **service name** (`redis`, `db`, ...).

## 3. Basic compose file

Each key under `services:` is one container. This replaces the `docker run` commands above.


```yaml
services:
  redis:
    image: redis
  db:
    image: postgres:14
  vote:
    image: voting-app
    ports:
      - 5000:80
  result:
    image: result-app
    ports:
      - 5001:80
  worker:
    image: worker
```

| `docker run` | Compose |
|---|---|
| `--name=vote` | The service key `vote` |
| `-p 5000:80` | `ports: - 5000:80` |
| Image argument | `image:` |

## 4. Build instead of pull

Use `build:` when the image doesn't exist yet. Compose builds it from the Dockerfile in the given directory.


```yaml
services:
  redis:
    image: redis
  db:
    image: postgres:14
  vote:
    build: ./vote  # Specify the location of directory that containes application code and dockerfile
    ports:
      - 5000:80
  result:
    build: ./result
    ports:
      - 5001:80
  worker:  
    build: ./worker
```

`redis` and `db` still use `image:`, since they come from Docker Hub as is.

## 5. Compose file versions



| Version | Top level | What changed |
|---|---|---|
| 1 | Services listed directly, no `version`, no `services:` key | Original format. Services connect with `links` |
| 2 | `version: "2"` + `services:` | Adds `services:` key, default network, `depends_on` |
| 3 | `version: "3"` + `services:` | Adds `deploy` (replicas), built for Swarm |
| Current | `services:` only | Compose Specification. `version:` is obsolete and ignored |

Version 1:

```yaml
redis:
  image: redis
vote:
  image: voting-app
  ports:
    - 5000:80
```

Version 2, `depends_on` starts `redis` before `vote`:

```yaml
version: "2"
services:
  redis:
    image: redis
  vote:
    image: voting-app
    ports:
      - 5000:80
    depends_on:
      - redis
```

Version 3, `deploy.replicas` runs 2 copies of `vote`:

```yaml
version: "3"
services:
  vote:
    image: voting-app
    ports:
      - 5000:80
    deploy:
      replicas: 2
```

Current specification, same as version 3 without the `version:` line:

```yaml
services:
  vote:
    image: voting-app
    ports:
      - 5000:80
    deploy:
      replicas: 2
```

## 6. Networks

By default, every service is on one shared network. Define your own networks to split services into tiers.


```yaml
services:
  redis:
    image: redis
    networks: [back-end]
  db:
    image: postgres:14
    networks: [back-end]
  vote:
    image: voting-app
    ports:
      - 5000:80
    networks: [front-end, back-end]
  result:
    image: result-app
    ports:
      - 5001:80
    networks: [front-end, back-end]
  worker:
    image: worker
    networks: [back-end]

networks:
  front-end:
  back-end:
```

| Network | Services | Why |
|---|---|---|
| `front-end` | `vote`, `result` | Faces the user |
| `back-end` | everything | Data layer and `worker` live only here, so they aren't exposed to the front end alone |

A service on several networks (`vote`, `result`) bridges the tiers.

## 7. Common commands

Run them from the directory containing the compose file.

| Command | Does |
|---|---|
| `docker compose up` | Create and start all services |
| `docker compose up -d` | Same, in the background |
| `docker compose up --build` | Rebuild images (for `build:` services) first |
| `docker compose -f 03vote-compose-build.yaml up -d` | Use a specific file |
| `docker compose ps` | List the project's containers |
| `docker compose logs -f` | Follow logs from all services |
| `docker compose down` | Stop and remove containers and networks |


