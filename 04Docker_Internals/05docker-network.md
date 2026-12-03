## Docker networks

A network decides which containers can talk to each other, and whether anything outside can reach them. See [port mapping](01port-mapping.md) for publishing a port.

### Built-in networks

Docker creates these three when it is installed. `bridge` is the default for `docker run`.

| Network | What it is | Containers reach each other | From outside the host |
|---|---|---|---|
| `bridge` | Private network on the host | By IP, on the same bridge | Publish a port (`-p 8080:80`) |
| `host` | No isolation. The container uses the host network stack | Same as any process on that host | Already on the host's ports. Port 80 in the container is port 80 on the host. Two containers cannot bind the same port |
| `none` | No network. Loopback only | No | No |

`-p` is for **inbound** traffic. On `bridge`, a container can already reach the internet without it.

`host` works on a Linux engine. Docker Desktop runs the engine in a VM, so `--network host` does not share the Windows host's ports.

`overlay` is a separate driver for containers across multiple hosts (Swarm). It is not created by default.

### User-defined bridge

Use one to keep a group of containers together and off the default bridge. Containers on different networks cannot reach each other.

```
docker network create [OPTIONS] NETWORK
```

```bash
docker network create --driver bridge --subnet 182.18.0.0/16 custom-isolated
docker network ls
```

| Flag | Does |
|---|---|
| `--driver bridge` | Single-host network. `bridge` is the default driver, so the flag can be omitted |
| `--subnet` | Address range assigned to containers on this network |
| `--internal` | Blocks traffic leaving this network. Without it, containers can still reach the internet |

```bash
docker run -d --name db --network custom-isolated mysql    # attach at start
docker network connect custom-isolated web                 # attach a running container
```

A container can join more than one network. Each network gives it a separate IP.

### Name resolution

| Where | How a container finds another |
|---|---|
| Default `bridge` | IP only. Container names do not resolve |
| User-defined network | Embedded DNS at `127.0.0.11` resolves container names, only for containers on **that same** network |

`ping db` works only when both containers share a user-defined network. Check an address with `docker inspect <container>`.

### Under the hood

Each container gets its own **network namespace** (its own interfaces and routes). Docker joins that namespace to a bridge with a **veth pair**: one end in the container, the other on the bridge.

### Commands

```
docker network ls
docker network inspect NETWORK
docker network connect NETWORK CONTAINER
docker network rm NETWORK
docker inspect CONTAINER
```

`docker network inspect` shows the subnet and the containers attached. `docker inspect` shows one container's IP. `docker network rm` fails while a container is still attached.

