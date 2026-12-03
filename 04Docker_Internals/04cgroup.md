## cgroups (Resource Limits)

### What is it?
By default, a container has no resource limits, so it can use all of the host's CPU and memory. Docker uses Linux **cgroups** (control groups) to cap how much a container can use.

### CPU Limit
```bash
docker run --cpus=0.5 ubuntu
```
- `--cpus=0.5` means the container gets at most half of one CPU core.

### Memory Limit
```bash
docker run --memory=100m ubuntu
```
- `--memory=100m` caps RAM at 100 MB. Exceeding it triggers an OOM (out of memory) kill.

### Combined
```bash
docker run --cpus=1.5 --memory=512m ubuntu
```

### Verify
```bash
docker stats
```
Shows live CPU and memory usage (`MEM USAGE / LIMIT`) per container.
