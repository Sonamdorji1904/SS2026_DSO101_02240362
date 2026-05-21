# KodeKloud Docker Labs Report

## Lab 2 – Docker Run (Beginner)

### Overview

This lab focuses on advanced `docker run` options including port mapping, image tagging, and container inspection. It builds on the basics covered in Lab 1.

---

### Q1 · How many containers are running on this host?

**Command:**
```bash
docker container ls
```

**Output:**
```
CONTAINER ID   IMAGE          COMMAND          CREATED          STATUS          PORTS                                            NAMES
d5259591611a   nginx:alpine   "/docker-..."    26 seconds ago   Up 24 seconds   0.0.0.0:3456->3456/tcp, 0.0.0.0:38080->80/tcp   vigorous_keller
```

**Answer:** 1 container is running.

---

### Q2 · What is the image used by the container?

**Command:**
```bash
docker container ls
```

**Answer:** `nginx:alpine`

**Concept:** The IMAGE column in `docker ps` output shows both the repository and tag of the image used.

---

### Q3 · How many ports are published on this container?

**Command:**
```bash
docker inspect $(docker container ls -aq)
```

**Output (relevant section):**
```json
"Ports": {
    "3456/tcp": [{ "HostIp": "0.0.0.0", "HostPort": "3456" }],
    "80/tcp":   [{ "HostIp": "0.0.0.0", "HostPort": "38080" }]
}
```

**Answer:** 2 ports are published container port `3456` mapped to host port `3456`, and container port `80` mapped to host port `38080`.

**Concept:** `docker inspect` returns detailed JSON about a container, including network configuration, port bindings, and environment variables.

---

### Q4 · Run `kodekloud/simple-webapp:blue` and map container port 8080 to host port 38282

**Command:**
```bash
docker run -d -p 38282:8080 kodekloud/simple-webapp:blue
```

**Flags used:**

| Flag | Purpose |
|------|---------|
| `-d` | Run in detached/background mode |
| `-p 38282:8080` | Map host port 38282 → container port 8080 |
| `image:tag` | Specify a specific image tag (`blue`) |

**Concept:** Port mapping syntax is always `HOST_PORT:CONTAINER_PORT`. The image tag `:blue` selects a specific variant of the image rather than the default `:latest`.

---

### Lab 2 Summary

| Concept | Details |
|---------|---------|
| Port mapping | `-p HOST:CONTAINER` syntax |
| Image tags | `image:tag` — use `:latest` if no tag specified |
| `docker inspect` | Returns full JSON metadata of a container |
| Detached mode | `-d` flag runs container in the background |

**Key takeaway:** `docker run` is highly configurable. Port mapping, naming, environment variables, and image tags can all be specified at runtime without modifying any image.

---

