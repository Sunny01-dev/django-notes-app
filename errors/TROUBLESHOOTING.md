# Deployment & Troubleshooting Log — Django Notes App (CI/CD + Docker + AWS EC2)

This document logs the real-world infrastructure, CI/CD, containerization, and application issues encountered and resolved while deploying the **Django + React + MySQL + Nginx** stack on **AWS EC2** using **Jenkins** and **Docker Compose**.

---

## Table of Contents

1. [Jenkins Built-In Node Offline (`/tmp` Disk Space Threshold)](#1-jenkins-built-in-node-offline-tmp-disk-space-threshold)
2. [Browser `ERR_CONNECTION_REFUSED` on Port `8000`](#2-browser-err_connection_refused-on-port-8000)
3. [Django Startup Crash: `AttributeError: 'NoneType' object has no attribute 'startswith'`](#3-django-startup-crash-attributeerror-nonetype-object-has-no-attribute-startswith)
4. [Jenkins Pipeline Conflict: Container Name `/nginx_cont` Already in Use](#4-jenkins-pipeline-conflict-container-name-nginx_cont-already-in-use)
5. [Docker BuildKit Cache Corruption: `parent snapshot does not exist`](#5-docker-buildkit-cache-corruption-parent-snapshot-does-not-exist)
6. [Database Connectivity & AWS EC2 Security Group Verification](#6-database-connectivity--aws-ec2-security-group-verification)
7. [API `500 Internal Server Error`: `KeyError: 'body'` in `api/views.py`](#7-api-500-internal-server-error-keyerror-body-in-apiviewspy)

---

## 1. Jenkins Built-In Node Offline (`/tmp` Disk Space Threshold)

### Symptom
Jenkins marked the **Built-In Node** as **offline**, blocking builds from running:
```text
Disk space is below threshold of 1.00 GiB. Only 449.55 MiB out of 454.30 MiB left on /tmp.
```

![Jenkins Built-In Node Offline](./troubleshooting-images/01-jenkins-builtin-node-tmp-space.png)

### Root Cause
On smaller Linux EC2 instances, `/tmp` is mounted in RAM (`tmpfs`) at 50% of total memory (~454 MiB). Because its total capacity is smaller than Jenkins' default `1.00 GiB` free temp space monitor threshold, Jenkins automatically takes the node offline.

### Resolution & Commands Executed

**Approach A — Adjust Jenkins Node Monitor Threshold (UI):**
1. Go to **Manage Jenkins → Nodes → Configure Monitors**.
2. Under **Free Temp Space**, lower the threshold from `1GiB` to `200MiB` and click **Save**.
3. Open **Built-In Node** and click **Bring this node back online**.

**Approach B — Move Jenkins `java.io.tmpdir` to Main Disk (`10.22 GiB` available):**
```bash
# Create a dedicated temp directory on the root disk
sudo mkdir -p /var/lib/jenkins/tmp
sudo chown jenkins:jenkins /var/lib/jenkins/tmp

# Override Jenkins systemd service environment
sudo systemctl edit jenkins
```
Add the following under `[Service]`:
```ini
[Service]
Environment="JAVA_OPTS=-Djava.io.tmpdir=/var/lib/jenkins/tmp"
```
Reload and restart Jenkins:
```bash
sudo systemctl daemon-reload
sudo systemctl restart jenkins
sudo systemctl status jenkins
```

---

## 2. Browser `ERR_CONNECTION_REFUSED` on Port `8000`

### Symptom
Running `docker ps` showed the container (`notes-app:latest`) in an `Up` state with port mapping `0.0.0.0:8000->8000/tcp`, yet accessing `http://<EC2_PUBLIC_IP>:8000` in the browser returned `ERR_CONNECTION_REFUSED`.

![Docker PS Showing Container Up](./troubleshooting-images/02-docker-ps-running-container.png)

![Browser ERR_CONNECTION_REFUSED](./troubleshooting-images/03-browser-err-connection-refused.png)

### Root Cause
Django's development server (`manage.py runserver`) spawns a `StatReloader` parent process that stays alive even when the main Django application thread crashes on startup. As a result, Docker reported the container as `Up`, even though nothing was listening on port `8000`.

### Diagnostic Commands Executed
```bash
# Check running and exited containers
docker ps
docker ps -a

# Inspect container logs to uncover the startup crash
docker logs compassionate_gagarin

# Test local port binding on the EC2 host
curl -I http://localhost:8000
```

---

## 3. Django Startup Crash: `AttributeError: 'NoneType' object has no attribute 'startswith'`

### Symptom
Inspecting `docker logs` revealed Django crashing immediately during database initialization:
```text
File "/usr/local/lib/python3.9/site-packages/django/db/backends/mysql/base.py", line 218, in get_connection_params
  if settings_dict["HOST"].startswith("/"):
AttributeError: 'NoneType' object has no attribute 'startswith'
```

![Django MySQL HOST NoneType Traceback](./troubleshooting-images/04-django-mysql-host-nonetype-error.png)

![Repeated Crash in Standalone Container](./troubleshooting-images/05-django-container-restart-same-error.png)

### Root Cause
In `notesapp/settings.py`, Django's MySQL configuration reads `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, and `DB_PORT` from environment variables. Running the application image standalone via `docker run` without `.env` or a running MySQL container left `DB_HOST` as `None`.

### Resolution & Commands Executed
Removed the standalone container and deployed the full multi-container stack (`nginx`, `django_app`, and `db`) using **Docker Compose** with the `.env` file loaded:
```bash
# Remove standalone crashing container
docker rm -f compassionate_gagarin

# Build and start the multi-container stack (Django + MySQL + Nginx)
docker compose up -d --build

# Verify all services are running
docker compose ps
```

---

## 4. Jenkins Pipeline Conflict: Container Name `/nginx_cont` Already in Use

### Symptom
During automated deployment via Jenkins, `docker compose up` failed with exit code `1`:
```text
Container nginx_cont  Creating
Container nginx_cont  Error response from daemon: Conflict. The container name "/nginx_cont" is already in use by container "91b42d73ac425e623e968ba7ec98adae425082454f4f804e4f6f8860418fbb85". You have to remove (or rename) that container to be able to reuse that name.
ERROR: script returned exit code 1
Finished: FAILURE
```

![Jenkins Container Name Conflict](./troubleshooting-images/06-docker-compose-nginx-container-conflict.png)

### Root Cause
`docker-compose.yml` defines static `container_name` values (`nginx_cont`, `django_cont`, `db_cont`). A leftover `nginx_cont` container from an earlier manual deployment conflicted with the new container created by the Jenkins pipeline.

### Resolution & Commands Executed
1. Removed the conflicting container on the EC2 server:
   ```bash
   docker rm -f nginx_cont
   ```
2. Updated the pipeline deploy workflow to tear down existing Compose containers before bringing up new ones:
   ```bash
   docker compose down || true
   docker compose up -d --build
   ```

---

## 5. Docker BuildKit Cache Corruption: `parent snapshot does not exist`

### Symptom
When re-running the Jenkins build, Docker BuildKit failed during the image export step:
```text
#12 ERROR: failed to prepare extraction snapshot "extract-563267737-LSu1" sha256:e69c42b46cd4227810e98c24d0113605c803b57e3f805998e35a5cda811fa39e: parent snapshot sha256:02c9cf31f0c76396a788097839e39269ddfc25c9fd904934282b85ce77b3443f does not exist: not found
```

![Docker BuildKit Parent Snapshot Error](./troubleshooting-images/07-docker-buildkit-parent-snapshot-error.png)

### Root Cause
Corrupted or orphaned BuildKit layer snapshot metadata remained in Docker's local cache after interrupted builds.

### Resolution & Commands Executed
Purged the BuildKit builder cache, removed the stale image, and restarted the Docker daemon:
```bash
# Clear corrupted BuildKit cache
docker builder prune -af

# Remove existing image layers
docker rmi -f django_app:latest || true

# Restart Docker daemon to reset snapshot state
sudo systemctl restart docker
```

---

## 6. Database Connectivity & AWS EC2 Security Group Verification

### Symptom
Once the frontend loaded in the browser, creating or persisting notes failed. Two hypotheses were checked:
1. Whether the MySQL container (`db_cont`) had crashed.
2. Whether port `3306` needed to be opened in the AWS EC2 Security Group.

![MySQL Container Healthy Status](./troubleshooting-images/08-mysql-db-container-healthy.png)

![AWS EC2 Security Group Inbound Rules](./troubleshooting-images/09-aws-ec2-security-group-rules.png)

### Root Cause Analysis
* `docker ps -a | grep db_cont` confirmed `db_cont` was `Up (healthy)` on `3306/tcp`.
* **Security Group Finding:** Opening port `3306` in AWS EC2 Inbound Rules is **not** required (and should remain closed for security) because `django_cont` and `db_cont` communicate internally over the private Docker bridge network (`notes-app-nw`), never traversing the EC2 public network interface.

### Diagnostic Commands Executed
```bash
# Confirm MySQL container health status
docker ps -a | grep db_cont

# Verify Django can connect to the MySQL service
docker exec -it django_cont python3 manage.py check --database default

# Ensure database migrations are applied
docker exec -it django_cont python3 manage.py migrate

# Inspect Django runtime logs for request-level errors
docker logs --tail 40 django_cont
```

---

## 7. API `500 Internal Server Error`: `KeyError: 'body'` in `api/views.py`

### Symptom
Checking `docker logs django_cont` pinpointed the actual error occurring when saving a note via `POST /api/notes/create/`:
```text
File "/app/backend/api/views.py", line 75, in createNote
  body=data['body']
KeyError: 'body'
Internal Server Error: /api/notes/create/
```

![Django Views KeyError Body Traceback](./troubleshooting-images/10-django-views-keyerror-body.png)

### Root Cause
In `api/views.py` (copied into `/app/backend/api/views.py` inside the container), `createNote` accessed `data['body']` using strict dictionary key lookup. When a request arrived without a `body` key (or with an empty payload), Python raised `KeyError: 'body'` and returned an HTTP `500` error before writing to MySQL.

### Resolution & Code Fix

Updated `createNote` in **`api/views.py`** to safely default missing `body` values using `.get()`:

```python
@api_view(['POST'])
def createNote(request):
    data = request.data
    note = Note.objects.create(
        body=data.get('body', '')
    )
    serializer = NoteSerializer(note, many=False)
    return Response(serializer.data)
```

Rebuilt and redeployed the stack, then verified clean logs:
```bash
# Rebuild and restart containers with the updated view
docker compose up -d --build

# Verify no KeyError or 500 tracebacks remain
docker logs --tail 20 django_cont
```

---

## Summary of Key DevOps Takeaways

* **Resource Monitoring:** Always align Jenkins node monitor thresholds (or `java.io.tmpdir`) with EC2 `tmpfs` sizing on smaller instances.
* **Container Health vs. App Health:** A running Docker process (`Up`) does not guarantee the web server inside bound its port—always check `docker logs` when debugging `ERR_CONNECTION_REFUSED`.
* **Idempotent CI/CD Pipelines:** Always run `docker compose down` (or `--force-recreate`) before `docker compose up` when static `container_name` values are used.
* **Network Isolation:** Keep database ports (`3306`) closed in AWS Security Groups when containers communicate over an internal Docker Compose network.
