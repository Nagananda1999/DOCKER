# Docker Swarm

Docker's built-in clustering. It joins several Docker hosts into one cluster and runs your containers across them.

## Core terms

- **Node**: A Docker host in the swarm
- **Manager**: Node that runs swarm commands and keeps cluster state
- **Worker**: Node that runs containers. Cannot run swarm commands
- **Service**: The app you declare: image, ports, network, replica count
- **Task**: One container of a service. Swarm places tasks on nodes
- **Replicas**: Number of tasks a service should run

- **You declare a service, not containers.** Swarm keeps the replica count running. If a task dies, swarm starts a replacement.

## Set up a cluster

1. On the manager, run `docker swarm init`. It prints a join command with a token.
2. On each worker, run that `docker swarm join` command.
3. On the manager, check the nodes with `docker node ls`.

To get the join command again: `docker swarm join-token worker`.

```
docker swarm init [OPTIONS]
docker swarm join --token TOKEN HOST:2377
```

```bash
docker swarm init --advertise-addr 192.168.1.10                  # manager; needed if the host has several IPs
docker swarm join --token SWMTKN-1-xxxx 192.168.1.10:2377        # worker
```

- Nodes talk on port `2377` (TCP, cluster management), `7946` (TCP/UDP, node communication) and `4789` (UDP, overlay traffic). Open them between nodes.
- Use an odd number of managers (3 or 5). The cluster keeps working if a minority of managers fails.

## docker service create

Deploys an app as a service. Swarm picks the nodes that run the replicas.

```
docker service create [OPTIONS] IMAGE [COMMAND] [ARG...]
```

```bash
docker service create --name web --replicas=3 my-web-server
docker service create --name web -e MODE=prod -p 80:80 --network web --replicas=3 my-web-server
```

| Flag | Does |
|---|---|
| `--name` | Service name. Used in later commands |
| `--replicas N` | Number of tasks to run |
| `-e KEY=VALUE` | Environment variable for the containers |
| `-p HOST:CONTAINER` | Publish a port on every node |
| `--network NAME` | Attach to a network. Must be an `overlay` network |

- Run it on a **manager** only.
- Every node must be able to pull the image. Push it to a registry first. An image that exists only on the manager will fail on workers.
- A published port works on every node, even nodes with no replica. Swarm routes the request to a running task.

## Overlay network

A network that spans all nodes in the swarm. Services need one to talk across hosts.

```
docker network create -d overlay NETWORK
```

```bash
docker network create -d overlay web    # run on the manager, before the service
```

## Manage services

| Command | Does |
|---|---|
| `docker service ls` | List services and replica counts (`2/3` means 2 of 3 running) |
| `docker service ps web` | Show which node runs each task |
| `docker service scale web=5` | Change the replica count |
| `docker service update --image my-web-server:2.0 web` | Roll out a new image across replicas |
| `docker service logs web` | Logs from all tasks |
| `docker service rm web` | Remove the service and its tasks |
| `docker node ls` | List nodes and their roles (manager only) |

