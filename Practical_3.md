# KodeKloud Docker Labs Report
## Lab 3 – Docker Images (Intermediate)

### Overview

This lab covers inspecting, building, and optimizing Docker images. It introduces Dockerfiles and demonstrates how to reduce image size by choosing lightweight base images.

---

### Q1 · How many images are available on this host?

**Command:**
```bash
docker image ls
```

**Answer:** 9 images (same initial set as Lab 1).

---

### Q2 · What tag was applied to the newly pulled NGINX image?

**Command:**
```bash
docker image ls
```

**Output:**
```
REPOSITORY   TAG           IMAGE ID       CREATED      SIZE
nginx        1.14-alpine   8a2fb25a19f5   4 years ago  16MB
```

**Answer:** `1.14-alpine`

---

### Q3 · What is the base image used in the `webapp-color` Dockerfile?

**Command:**
```bash
cat webapp-color/Dockerfile
```

**Dockerfile contents:**
```dockerfile
FROM python:3.6

RUN pip install flask

COPY . /opt/

EXPOSE 8080

WORKDIR /opt

ENTRYPOINT ["python", "app.py"]
```

**Answer:** `python:3.6`

**Concept:** The `FROM` instruction sets the base image. Every Dockerfile must begin with `FROM`.

---

### Q4 · What is the command used to RUN the application inside the container?

**Answer:** `python app.py`

**Concept:** The `ENTRYPOINT` instruction defines the executable that runs when the container starts. Here it is `["python", "app.py"]`.

---

### Q5 · What port does the web application run on inside the container?

**Answer:** `8080`

**Concept:** The `EXPOSE` instruction documents which port the application listens on inside the container. It does NOT publish the port that requires `-p` at `docker run` time.

---

### Q6 · Build a Docker image named `webapp-color` from the Dockerfile

**Command:**
```bash
docker build -t webapp-color webapp-color/
```

**Flags used:**

| Flag | Purpose |
|------|---------|
| `-t webapp-color` | Tag/name the resulting image |
| `webapp-color/` | Path to the directory containing the Dockerfile |

---

### Q7 · Run a container from `webapp-color` and expose container port 8080 on host port 8282

**Command:**
```bash
docker container run -d -p 8282:8080 webapp-color
```

---

### Q8 · What is the approximate size of the `webapp-color` image?

**Command:**
```bash
docker image ls | grep "webapp-color"
```

**Output:**
```
webapp-color   latest   e742f4d8648f   6 minutes ago   913MB
```

**Answer:** ~913 MB, very large because `python:3.6` is a full Debian-based image.

---

### Q9 · Build a smaller image using a lightweight base — `webapp-color:lite`

**Step 1 – Modify the Dockerfile:**
```dockerfile
FROM python:3.6-alpine

RUN pip install flask

COPY . /opt/

EXPOSE 8080

WORKDIR /opt

ENTRYPOINT ["python", "app.py"]
```

**Step 2 – Build the optimised image:**
```bash
docker build -t webapp-color:lite .
```

**Concept:** `python:3.6-alpine` is based on Alpine Linux, a minimal distribution (~5 MB base). It reduces the final image size dramatically from ~913 MB down to under 150 MB.

---

### Q10 · Run the optimised image on host port 8383

**Command:**
```bash
docker container run -d -p 8383:8080 webapp-color:lite
```

---

### Image Size Comparison

| Image | Base | Approximate Size |
|-------|------|-----------------|
| `webapp-color:latest` | `python:3.6` (Debian) | ~913 MB |
| `webapp-color:lite` | `python:3.6-alpine` (Alpine) | < 150 MB |

**Savings: ~85% reduction** by switching to an Alpine-based image with no change to application behaviour.

---

### Dockerfile Instructions Reference

| Instruction | Purpose |
|-------------|---------|
| `FROM` | Set the base image |
| `RUN` | Execute a command during image build |
| `COPY` | Copy files from host into the image |
| `EXPOSE` | Document the port the app listens on |
| `WORKDIR` | Set the working directory inside the container |
| `ENTRYPOINT` | Define the default executable at container startup |
| `CMD` | Provide default arguments to `ENTRYPOINT` |

---

### Lab 3 Summary

This lab demonstrated the full image lifecycle from inspecting a Dockerfile to building, running, and optimising a custom image. The most important takeaways are:

- Always choose the smallest suitable base image (prefer `-alpine` or `-slim` variants).
- `EXPOSE` is documentation only; use `-p` at runtime to publish ports.
- `docker build -t name:tag path/` is the standard build command.
- Image tags (e.g., `:lite`, `:blue`) are essential for version management in production workflows.
