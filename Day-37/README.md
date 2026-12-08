# Day 37 – Copy File to Docker Container

## Task Overview

The Nautilus DevOps team needed to copy an encrypted file from the Docker host to a running container on Application Server 1.

The objective was to transfer the file without modifying its contents.

## Task Requirements

1. Connect to Application Server 1.
2. Identify the running container named `ubuntu_latest`.
3. Copy `/tmp/nautilus.txt.gpg` from the Docker host.
4. Place the file inside `/tmp/` in the container.
5. Ensure the file remains unchanged.

## Implementation

### 1. Check Running Containers

```bash
docker ps
```

### 2. Copy the File into the Container

Used the Docker `cp` command:

```bash
docker cp /tmp/nautilus.txt.gpg ubuntu_latest:/tmp/
```

### 3. Verify the File Inside the Container

```bash
docker exec ubuntu_latest ls -l /tmp/nautilus.txt.gpg
```

### 4. Verify File Integrity

Compared the checksum of the source and destination files:

On the Docker host:

```bash
md5sum /tmp/nautilus.txt.gpg
```

Inside the container:

```bash
docker exec ubuntu_latest md5sum /tmp/nautilus.txt.gpg
```

Both checksums should match, confirming


