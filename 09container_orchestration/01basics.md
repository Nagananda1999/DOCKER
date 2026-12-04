# Container Orchestration Basics

## The problem

- **Load grows.** One container can't keep up, so you run more instances.
- **Containers fail.** A container can crash, or the Docker host itself can fail.
- **Manual work doesn't scale.** Watching hundreds of containers by hand isn't feasible.

## What it is

A set of tools and scripts that runs containers in production. You declare how many instances you want, and the orchestrator keeps them running.

## What an orchestrator does

- **Deploy at scale:** start many instances in one command.
- **Recover from failure:** replace containers or hosts that fail.
- **Scale with load:** add or remove instances as load changes (some tools).
- **Add hosts:** bring in new machines automatically (some tools).
- **Networking:** advanced networking and load balancing across instances.

## The two main options

| | Docker Swarm | Kubernetes |
|---|---|---|
| Built into | Docker Engine | Separate system |
| Complexity | Simple | More features, more setup |
| CLI | `docker service ...` | `kubectl ...` |
| Best for | Smaller, simpler setups | Large, complex setups |

## docker service create (Swarm)

Deploys a service: a set of identical containers managed by Swarm.

```
docker service create [OPTIONS] IMAGE [COMMAND] [ARG...]
```

```bash
docker service create --replicas=100 node:20    # run 100 instances of the node:20 image
```

| Flag | Does |
|---|---|
| `--replicas` | Number of container instances to run |
