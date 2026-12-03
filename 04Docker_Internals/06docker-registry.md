## Docker registries

A registry is where Docker images are stored. Docker pulls images from a registry and pushes images to one. A registry holds repositories, and each repository holds the tagged versions of one image.

### Image name anatomy

`docker run nginx` is shorthand for the full name:

```
docker.io/library/nginx:latest
```

| Part | Example | Meaning |
|---|---|---|
| Registry | `docker.io` | Where the image lives. Docker Hub is used if omitted |
| Namespace | `library` | Account or org that owns the image. `library` holds official images |
| Repository | `nginx` | Image name |
| Tag | `latest` | Version. `latest` is used if omitted |

### Popular registries

- **Docker Hub**: `docker.io`. The default registry
- **GitHub Container Registry**: `ghcr.io`
- **AWS ECR**: `<account>.dkr.ecr.<region>.amazonaws.com`
- **Azure Container Registry**: `<name>.azurecr.io`
- **Google Artifact Registry**: `<region>-docker.pkg.dev`

### Docker Hub pull limits

| Access | Limit |
|---|---|
| Anonymous | 100 pulls per 6 hours, per IP |
| Logged in, free account | 200 pulls per 6 hours |
| Paid plan | Unlimited |

- Log in with `docker login` to get the higher free limit.
- If you pull images often, use a private registry or host your own. This avoids the limits.

### Push to a private registry

1. Pull or build the image locally.
2. Tag it with the registry address. Docker uses the tag name to decide where to push.
3. Push it.

```bash
docker login myregistry.com:5000                                  # authenticate first
docker pull nginx                                                 # image from Docker Hub
docker image tag nginx myregistry.com:5000/nginx                  # tag with registry address
docker push myregistry.com:5000/nginx                             # push to private registry
```

`docker tag` is a shorter form of `docker image tag`.

### Run your own registry

The official `registry` image starts a private registry on port 5000.

```bash
docker run -d -p 5000:5000 --name registry registry:2
```

Localhost works without TLS. A registry on another host needs TLS.
