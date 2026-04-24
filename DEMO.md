# Docksmith — Live Demo Script

> **Before starting:** Open terminal in `/home/chandan-b/Documents/CC_Project`

---

## PRE-DEMO RESET
> Run this ONCE before presenting to ensure a clean state.

```bash
sudo ./docksmith rmi myapp:latest 2>/dev/null
sudo chmod 644 ~/.docksmith/layers/*.tar
sudo bash -c 'echo "{\"entries\":{}}" > /home/chandan-b/.docksmith/cache/index.json && chmod 644 /home/chandan-b/.docksmith/cache/index.json'
echo "Ready!"
```

---

## PART 1 — Project Overview

### 1.1 Show the project structure
```bash
ls
```
> Point out: `cmd/`, `internal/`, `sample-app/`, `go.mod`, `setup.sh`

---

### 1.2 Show zero external dependencies (pure Go stdlib)
```bash
cat go.mod
```
> *"No external packages — only the Go standard library. The entire container engine is built from scratch."*

---

### 1.3 Show the CLI works
```bash
./docksmith
```

---

## PART 2 — Image Storage (your layer)

### 2.1 Show the base image is already imported
```bash
./docksmith images
```
> *"python:3.11-alpine was imported once using docker save. It's now stored locally. No internet needed from this point."*

---

### 2.2 Show the manifest your image layer created
```bash
cat ~/.docksmith/images/python_3.11-alpine.json
```
> *"This JSON manifest was created by my `SaveManifest()` function in `internal/image/image.go`. It contains the image's SHA-256 digest, runtime config, and a list of layer digests."*

---

### 2.3 Show the layer files on disk
```bash
ls -lh ~/.docksmith/layers/
```
> *"Each layer is a content-addressed tar file — the filename IS the SHA-256 hash of the file contents."*

---

## PART 3 — The Docksmithfile

### 3.1 Show the input file
```bash
cat sample-app/Docksmithfile
```
> *"This is the Docksmithfile — similar to a Dockerfile. It uses all 6 supported instructions: FROM, WORKDIR, ENV, COPY, RUN, CMD."*

---

### 3.2 Show the app we're containerizing
```bash
cat sample-app/app.py
```
> *"A simple Python app that prints ENV variables, the working directory, and writes a file to /tmp to test isolation."*

---

## PART 4 — Building (Cold Build — all CACHE MISS)

```bash
sudo ./docksmith build --no-cache -t myapp:latest sample-app/
```

**Expected output:**
```
Step 1/8 : FROM python:3.11-alpine
Step 2/8 : WORKDIR /app
Step 3/8 : ENV GREETING=Hello
Step 4/8 : ENV TARGET=World
Step 5/8 : ENV APP_MODE=production
Step 6/8 : COPY app.py /app/app.py [CACHE MISS] 0.73s
Step 7/8 : RUN chmod +x /app/app.py [CACHE MISS] 2.13s
Step 8/8 : CMD ["/usr/local/bin/python", "/app/app.py"]
Successfully built <id> myapp:latest (2.86s)
```

> *"First build — COPY and RUN show [CACHE MISS] because my cache layer had no record of them. It computed the layer, stored it, and saved the cache key."*

---

## PART 5 — Cache Layer (your layer)

### 5.1 Show what the cache stored after the build
```bash
cat ~/.docksmith/cache/index.json
```
> *"My `Store()` function in `internal/cache/cache.go` wrote this. Each entry maps a SHA-256 cache key to a layer digest. The key is computed from the instruction, ENV state, workdir, and file hashes."*

---

### 5.2 Warm rebuild — all CACHE HIT (instant)
```bash
sudo ./docksmith build -t myapp:latest sample-app/
```

**Expected output:**
```
Step 6/8 : COPY app.py /app/app.py [CACHE HIT] 0.00s
Step 7/8 : RUN chmod +x /app/app.py [CACHE HIT] 0.00s
Successfully built myapp:latest (0.00s)
```

> *"Identical source — my `Lookup()` found both cache keys and returned the saved layer digest. Zero work done, zero seconds."*

---

### 5.3 Partial cache — edit a file, only downstream steps miss
```bash
echo "# demo change" >> sample-app/app.py
sudo ./docksmith build -t myapp:latest sample-app/
```

**Expected output:**
```
Step 6/8 : COPY app.py /app/app.py [CACHE MISS] 0.73s   ← file hash changed
Step 7/8 : RUN chmod +x /app/app.py [CACHE MISS] 2.13s  ← forced by upstream miss
Successfully built myapp:latest
```

> *"Changed one file. My `ComputeKey()` hashes the file content, so the key no longer matches → CACHE MISS. RUN also misses because it depends on COPY's layer."*

---

## PART 6 — Running the Container

### 6.1 List images
```bash
./docksmith images
```
> *"My `ListManifests()` reads all JSON files in `~/.docksmith/images/`. The ID is the first 12 characters of the SHA-256 digest."*

---

### 6.2 Run the container
```bash
sudo ./docksmith run myapp:latest
```
> *"Assembles all image layers into a temp rootfs, then executes inside a chroot + PID namespace."*

---

### 6.3 Override environment variables at runtime
```bash
sudo ./docksmith run -e GREETING=Howdy -e TARGET=Teacher myapp:latest
```
> *"The -e flag overrides the ENV values baked into the image. My `BuildEnvList()` merges them — overrides always win."*

---

## PART 7 — ⭐ KEY DEMO: Container Isolation

```bash
# Run the container — it writes /tmp/container-was-here.txt INSIDE the container
sudo ./docksmith run myapp:latest

# Now check if that file exists on the HOST
ls /tmp/container-was-here.txt
```

**Expected:** `ls: cannot access '/tmp/container-was-here.txt': No such file or directory`

> *"The container wrote a file to /tmp — but it does NOT exist on the host. The chroot + mount namespace completely isolates the container's filesystem from the host. This is the fundamental guarantee of any container runtime."*

---

## PART 8 — Cleanup

```bash
sudo ./docksmith rmi myapp:latest
./docksmith images
```
> *"My `RemoveManifest()` deletes the JSON and all associated layer files. Only the base python image remains."*

---

## QUICK REFERENCE — All Commands In Order

```bash
# PRE-DEMO RESET
sudo ./docksmith rmi myapp:latest 2>/dev/null
sudo chmod 644 ~/.docksmith/layers/*.tar
sudo bash -c 'echo "{\"entries\":{}}" > /home/chandan-b/.docksmith/cache/index.json && chmod 644 /home/chandan-b/.docksmith/cache/index.json'

# Show project
ls
cat go.mod

# Show image store
./docksmith images
cat ~/.docksmith/images/python_3.11-alpine.json
ls -lh ~/.docksmith/layers/

# Show Docksmithfile
cat sample-app/Docksmithfile
cat sample-app/app.py

# Cold build
sudo ./docksmith build --no-cache -t myapp:latest sample-app/

# Show cache
cat ~/.docksmith/cache/index.json

# Warm rebuild (instant, all cache hits)
sudo ./docksmith build -t myapp:latest sample-app/

# Partial cache (change a file)
echo "# demo change" >> sample-app/app.py
sudo ./docksmith build -t myapp:latest sample-app/

# List images
./docksmith images

# Run container
sudo ./docksmith run myapp:latest

# ENV override
sudo ./docksmith run -e GREETING=Howdy -e TARGET=Teacher myapp:latest

# Isolation proof ⭐
sudo ./docksmith run myapp:latest
ls /tmp/container-was-here.txt   # → No such file or directory

# Cleanup
sudo ./docksmith rmi myapp:latest
./docksmith images
```
