## Port Mapping

###  What is Port Mapping?
Port mapping exposes a container's internal port to the host machine.

###  Syntax
```bash
docker run -p <host_port>:<container_port> <image>
```

###  Example
```bash
docker run -d -p 8080:80 nginx
```

- Host Port: `8080`
- Container Port: `80`

Access application:

```text
http://localhost:8080
```

###  Multiple Port Mapping
```bash
docker run -p 8080:80 -p 8443:443 nginx
```

###  Verify
```bash
docker ps
```

Output:
```text
0.0.0.0:8080->80/tcp
```