## Docker Engine

The **Docker Engine** is the software. The machine it runs on is the **Docker host** (hardware, OS, and this software).

Installing Docker gives you three pieces:

| Piece | What it is |
|---|---|
| `dockerd` | Long-running daemon. Owns images, networks, volumes, registry login, and the API. |
| REST API | The interface `dockerd` serves. Clients send instructions here. |
| `docker` CLI | The client. It never starts a container itself. It talks to `dockerd` over the API. |

Same CLI, any engine: point it at another host and the images, containers, volumes, and networks you see are that host's.

## Run against a remote engine

Sends the command to a Docker Engine on another machine. The container runs there. Your machine only sends the request. That host must have Docker installed, and SSH to it must work.

```
docker -H ssh://USER@HOST run [OPTIONS] IMAGE [COMMAND] [ARG...]
```

```powershell
docker -H ssh://user@host run -d --name redis redis:7-alpine
$env:DOCKER_HOST = "ssh://user@host"   # same target for every later command in this session
```

`-H` (`--host`) goes before the subcommand. `ssh://` makes the CLI open an SSH connection and speak the API to the remote `dockerd`.

## Who starts the container

`dockerd` does not create the container process. It hands the work down.

```mermaid
flowchart LR
  CLI["docker CLI"] -->|REST API| dockerd
  dockerd --> containerd
  containerd --> shim["containerd-shim"]
  shim --> runc
  runc --> kernel["Linux kernel"]
```

| Piece | Job | After start |
|---|---|---|
| `dockerd` | API, images, networks, volumes, registry auth. Asks containerd to run the container. | Keeps running |
| `containerd` | Pulls and stores images, manages the lifecycle, supervises the container. Not Docker-specific. | Keeps running |
| `containerd-shim` | Parent of the container process. containerd calls this, not runc, to create and stop. | Stays. Container survives a `dockerd` restart. |
| `runc` | OCI runtime. Given the rootfs and config, asks the kernel for namespaces and cgroups, then starts the process. | Exits |

A pull is the same split: you ask `dockerd`; `containerd` fetches the layers from the registry.

Kubernetes does not call runc. The kubelet talks to a CRI runtime — usually containerd, sometimes CRI-O — and that runtime calls runc.

## What a container actually is

A container is a process on the host. There is no second kernel and no hard wall. `ps` on the host lists it. Isolation is two kernel features:

- **Namespaces** — what the process can see
- **cgroups** — how much CPU, memory, and I/O it can use

| Namespace | Isolates |
|---|---|
| PID | Process IDs. The app is PID 1 inside; the host sees a normal PID. |
| Network | Interfaces, addresses, ports |
| Mount | Which filesystems it sees |
| IPC | Shared memory and semaphores |
| UTS | Hostname |
| User | User and group IDs. **Off by default.** On only with `userns-remap`. |

On Docker Desktop for Windows, that kernel is the Linux VM's. Windows itself is not the kernel the container shares.


