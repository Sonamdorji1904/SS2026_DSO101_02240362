# KodeKloud Docker Labs Report
 
> **Labs Covered:** Docker Basic Commands (Beginner) · Docker Run (Beginner) · Docker Images (Intermediate)

---

## Lab 1 – Docker Basic Commands (Beginner)

### Overview

This lab introduces the essential Docker commands for inspecting, running, stopping, and removing containers and images. All tasks are completed against a live Docker host accessible via the browser terminal.

---

### Q1 · What is the version of Docker Server Engine running on the host?

**Command:**
```bash
docker version
```

**Key output:**
```
Server: Docker Engine - Community
 Engine:
  Version: 20.10.24
```

**Concept:** `docker version` displays both client and server version information, including API version, Go version, and OS/architecture.

---

### Q2 · How many containers are running on this host?

**Command:**
```bash
docker ps
```

**Output:** An empty table, no containers are currently running.

**Concept:** `docker ps` lists only running containers. An empty result means zero active containers.

---

### Q3 · How many images are available on this host?

**Command:**
```bash
docker image ls
```

**Output (sample):**
```
REPOSITORY                      TAG       IMAGE ID       CREATED        SIZE
redis                           latest    eca1379fe8b5   5 months ago   117MB
mysql                           latest    8189e588b0e8   5 months ago   564MB
nginx                           latest    6efc10a0510f   5 months ago   142MB
postgres                        latest    ceccf204404e   5 months ago   379MB
nginx                           alpine    8e75cbc5b25c   5 months ago   41MB
alpine                          latest    9ed4aefc74f6   5 months ago   7.04MB
ubuntu                          latest    08d22c0ceb15   6 months ago   77.8MB
kodekloud/simple-webapp-mysql   latest    129dd9f67367   4 years ago    96.6MB
kodekloud/simple-webapp         latest    c6e3cd9aae36   4 years ago    84.8MB
```

**Answer:** 9 images are available.

---

### Q4 · Run a container using the `redis` image

**Command:**
```bash
docker run redis
```

**Concept:** `docker run` creates and starts a container from the specified image. If the image is not available locally, Docker pulls it from Docker Hub automatically.

---

### Q5 · Stop the container you just created

**Command:**
```bash
docker container stop redis
```

**Concept:** `docker stop` sends a SIGTERM signal to the main process inside the container, allowing it to shut down gracefully.

---

### Q6 · How many containers are RUNNING on this host now?

**Command:**
```bash
docker container ls
```

**Output (sample):**
```
CONTAINER ID   IMAGE          COMMAND        CREATED          STATUS          PORTS   NAMES
328767d33822   alpine         "sleep 1000"   28 seconds ago   Up 26 seconds           priceless_noether
26a04b0207ab   nginx:alpine   "/docker-..."  30 seconds ago   Up 28 seconds   80/tcp  nginx-2
ad931ecf7142   nginx:alpine   "/docker-..."  33 seconds ago   Up 30 seconds   80/tcp  nginx-1
8b4374345f28   ubuntu         "sleep 1000"   36 seconds ago   Up 32 seconds           awesome_northcut
```

**Answer:** 4 containers are running.

---

### Q7 · How many containers are PRESENT on the host (including stopped)?

**Command:**
```bash
docker container ls -a
```

**Concept:** The `-a` (or `--all`) flag includes containers in all states running, exited, and created. Without `-a`, only running containers are shown.

**Answer:** 6 containers total (4 running + 2 exited).

---

### Q8 · What is the image used to run the `nginx-1` container?

**Command:**
```bash
docker container ls -a
```

**Answer:** `nginx:alpine` — visible in the IMAGE column of the output.

---

### Q9 · What is the name of the container created using the `ubuntu` image?

**Command:**
```bash
docker container ls -a
```

**Answer:** `awesome_northcut`

---

### Q10 · What is the ID of the container using `alpine` that is NOT running?

**Command:**
```bash
docker container ls -a | grep 'alpine' | grep 'Exited'
```

**Output:**
```
829529f8f010   alpine   "/bin/sh"   8 minutes ago   Exited (0) 8 minutes ago   zen_boyd
```

**Answer:** `829529f8f010`

---

### Q11 · Delete ALL containers from the Docker host (running and stopped)

**Commands:**
```bash
docker rm $(docker ps -aq) --force
```

**Concept:** `docker ps -aq` lists all container IDs quietly. Passing this to `docker rm --force` removes all of them, stopping running ones first.

---

### Q12 · Delete the `ubuntu` image

**Command:**
```bash
docker image rm ubuntu
```

**Concept:** `docker image rm` (or `docker rmi`) removes a local image. The image must not be used by any running container.

---

### Q13 · Pull the `nginx:1.14-alpine` image (do NOT create a container)

**Command:**
```bash
docker pull nginx:1.14-alpine
```

**Concept:** `docker pull` downloads an image from Docker Hub without starting a container.

---

### Q14 · Run a container from `nginx:1.14-alpine` and name it `webapp`

**Command:**
```bash
docker run -d --name webapp nginx:1.14-alpine
```

**Flags used:**

| Flag | Purpose |
|------|---------|
| `-d` | Detached mode (runs in background) |
| `--name` | Assigns a custom name to the container |

---

### Q15 · Cleanup – delete all images on the host

**Commands:**
```bash
docker image ls -aq
docker image rm $(docker image ls -aq) --force
```

**Concept:** `docker image ls -aq` lists all image IDs quietly. Chaining with `docker image rm --force` removes all local images.

---

### Lab 1 Summary

| Command | Purpose |
|---------|---------|
| `docker version` | Show Docker client and server version |
| `docker ps` / `docker ps -a` | List running / all containers |
| `docker run` | Create and start a container |
| `docker stop` | Gracefully stop a running container |
| `docker rm` | Remove a container |
| `docker image ls` | List local images |
| `docker pull` | Download an image from Docker Hub |
| `docker image rm` | Remove a local image |

---

