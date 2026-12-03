##  Docker Storage

### 1 Where Docker stores data

Docker keeps its data in `/var/lib/docker` on a Linux host.

| Folder | Holds |
|---|---|
| `containers/` | Container data |
| `image/` | Image metadata |
| `volumes/` | Named volume data |
| `overlay2/` | Image and container layer files |

### 2 Layered architecture

- Each Dockerfile instruction creates a read-only layer.
- Layers are cached and shared between images.
- Image layers cannot be changed after the build.

Example: `my-custom-app` and `my-custom-app-2` share the Ubuntu, apt, and pip layers. Only the source code and entrypoint layers differ.

### 3 Container writable layer

- `docker run` adds a thin writable layer on top of the image layers.
- Runtime writes (logs, temp files) go here.
- The layer lives only as long as the container. Removing the container deletes it.

### 4 Storage driver

- Manages the layers, the file system, and the writable layer.
- Handles copy-on-write: a file from a read-only layer is copied to the writable layer before it changes.
- Common drivers: `overlay2` (default on Linux), `btrfs`, `zfs`.

```bash
docker info                  # look for "Storage Driver"
```

### 5 Named volume vs bind mount

Mount storage when data must outlive the container.

| | Named volume | Bind mount |
|---|---|---|
| Managed by | Docker (`/var/lib/docker/volumes/<name>/_data`) | You (host folder) |
| Use for | Database, uploads | Config, code you edit |
| `-v` | `-v mydata:/app/data` | `-v /host/path:/app/config` |
| `--mount` | `--mount type=volume,source=mydata,target=/app/data` | `--mount type=bind,source=/host/path,target=/app/config` |

- `-v` and `--mount` do the same job. `--mount` is more explicit.
- `-v` creates a missing host folder for a bind mount. `--mount` fails instead.
- Target = the path the app writes to (MySQL: `/var/lib/mysql`).

### 6 Volume commands

```bash
docker volume create mydata
docker volume ls
docker volume inspect mydata
docker volume rm mydata
```

`docker volume rm` works only when no container is using the volume. It deletes a named volume. It does not delete a bind-mount folder.
