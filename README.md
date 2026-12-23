# Deployment Architecture Benchmark

![image alt](https://github.com/MostafaAI10/Deployment-Architecture-Benchmark/blob/199bb659963111685a0e4faf7aa844c3ceda3eb7/Banner.png)

One Service, Four Deployments.

Benchmarking the same Flask & PostgreSQL service across four deployment architectures: **Virtual Machines**, **Docker Containers**, **Kubernetes**, and **Hybrid**. Comparing startup time, resource usage, scalability, resilience, and data persistence through real-world experiments.


https://github.com/user-attachments/assets/eff22b00-c50a-4b49-95e2-35dea36e8992


## Team

| Member | Role |
|---|---|
| Mostafa Abdelhamed | Documentation lead and hybrid integration (Stage 4) |
| Fatma Ahmed | Kubernetes engineer (Stage 3) |
| Basmala Nabil | VM engineer (Stage 1) |
| Steven Wael | Container engineer (Stage 2) |

The application (frontend, backend, database) was built by all four members. The team worked on one machine and carried
out every stage together, so every member took part in all stages; the roles name who led each part. The team size of four
was agreed with the course instructor.

## Status (all four stages executed)

| Stage | Result | Evidence |
|---|---|---|
| 1. Virtual machine | Service opens in the host browser through Nginx; data survives a restart of PostgreSQL and the application | Report, Figures 3 to 5 |
| 2. Containers | Two containers on one network, data in a named volume, `docker compose down` and `up -d` keep the data | Report, Figures 6 to 8 |
| 3. Kubernetes | Deployment with 2 replicas behind a Service, self-healing (Pod replaced), scaling 2 to 4 with one command, PVC keeps the data | Report, Figures 9 to 13 |
| 4. Hybrid | Pods on Kubernetes use PostgreSQL on the VM; data intact after deleting every application Pod; automatic recovery after a database outage | Report, Figures 14 to 19 |

Environment used: Windows 11 (24 GB RAM), VMware Workstation with Ubuntu 26.04.1 LTS (4 GB RAM, 2 vCPUs, NAT network
192.168.66.0/24), Docker Desktop (engine 29.9.3), minikube v1.39.0 (Kubernetes v1.37.0), kubectl v1.36.1.

## Architecture

```
Browser --HTTP/JSON--> Flask (gunicorn) --SQLAlchemy--> PostgreSQL
```

* Flask also serves `frontend/` (containers, Kubernetes). On the VM, Nginx serves it and proxies `/api/` to gunicorn.
* The frontend calls a relative `/api`, so no CORS is needed. Sessions are signed cookies, so any number of replicas work
  with the same `SECRET_KEY`.
* `GET /api/health` is the liveness check (no database access). `GET /api/ready` is the readiness check (`SELECT 1`, returns
  503 when the database is unreachable).
* Only `DB_HOST` and the credentials change between stages.

| Model | Application | Database |
|---|---|---|
| VM | gunicorn under systemd behind Nginx | PostgreSQL 18 on the same VM |
| Containers | container `quiz-app` | container `quiz-db` (postgres:16-alpine) with volume `quiz-db-data` |
| Kubernetes | Deployment `quiz-app`, 2 replicas, NodePort Service | Deployment `quiz-db` (postgres:16-alpine) with PVC `quiz-db-pvc` |
| Hybrid | Deployment `quiz-app` on Kubernetes | PostgreSQL 18 on the VM, reached at the VM IP address |

Details and diagrams: [ARCHITECTURE.md](ARCHITECTURE.md). Endpoints: [API.md](API.md).


## Project Structure

```text
Deployment-Architecture-Benchmark/
│
├── backend/
│   ├── app/
│   │   ├── auth/
│   │   │   └── decorators.py
│   │   ├── routes/
│   │   │   ├── admin.py
│   │   │   ├── auth_routes.py
│   │   │   ├── health.py
│   │   │   ├── student.py
│   │   │   └── util.py
│   │   ├── services/
│   │   │   ├── grading.py
│   │   │   └── validation.py
│   │   ├── __init__.py
│   │   ├── config.py
│   │   ├── db.py
│   │   ├── errors.py
│   │   ├── models.py
│   │   └── serializers.py
│   ├── tests/
│   ├── pytest.ini
│   ├── requirements.txt
│   ├── requirements-dev.txt
│   └── run.py
│
├── frontend/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   ├── admin.js
│   │   ├── api.js
│   │   ├── app.js
│   │   ├── auth.js
│   │   └── student.js
│   ├── admin-questions.html
│   ├── admin-quiz.html
│   ├── admin-results.html
│   ├── admin.html
│   ├── dashboard.html
│   ├── index.html
│   ├── login.html
│   ├── quiz-details.html
│   ├── quiz.html
│   ├── quizzes.html
│   ├── register.html
│   ├── result.html
│   └── results.html
│
├── database/
│   ├── seed.py
│   └── wait_for_db.py
│
├── vm/
│   └── quiz-app.service
│
├── nginx/
│   └── nginx.conf
│
├── k8s/
│   ├── hybrid/
│   │   └── configmap-hybrid.yaml
│   ├── configmap.yaml
│   ├── deployment.yaml
│   ├── postgres.yaml
│   ├── secret.example.yaml
│   └── service.yaml
│
├── scripts/
│   └── entrypoint.sh
│
├── tests/
│   └── frontend/
│       ├── mock_api.py
│       └── test_frontend_e2e.py
│
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .gitignore
├── .env.example
│
├── README.md
├── ARCHITECTURE.md
├── API.md
├── DEPLOYMENT.md
├── MEASUREMENTS.md
└── TESTING.md
```

## Features

* **Students:** register, log in and out, dashboard, browse active quizzes, answer multiple-choice questions, server-side
  grading with a per-question review, attempt history.
* **Administrators:** create, edit and delete quizzes, questions and choices (one correct choice), hide quizzes, view all
  attempts and per-quiz summaries.

## Technology

HTML, CSS and JavaScript (Fetch API); Python 3.12, Flask 3.1.1, SQLAlchemy 2.0.36, psycopg2-binary 2.9.10, gunicorn 23.0.0;
PostgreSQL 16 (containers) and 18 (VM); Nginx 1.28.3 (VM); Docker, minikube, kubectl.

## Repository layout

```
backend/app/        Flask application (routes, services, models, config)
backend/tests/      pytest suite (needs PostgreSQL)
frontend/           static pages, css/, js/
database/           seed.py (schema and sample data), wait_for_db.py
scripts/            entrypoint.sh (container start-up)
nginx/nginx.conf    Nginx site for the VM
vm/quiz-app.service systemd unit for the VM
k8s/                configmap, postgres, deployment, service, secret.example, hybrid/configmap-hybrid.yaml
tests/frontend/     browser tests (Playwright)
Dockerfile  docker-compose.yml  .env.example
README.md  ARCHITECTURE.md  API.md  DEPLOYMENT.md  TESTING.md  MEASUREMENTS.md
```

## Configuration

Everything is read from environment variables. Copy `.env.example` to `.env`, edit it and **never commit `.env`**.

| Variable | Meaning |
|---|---|
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | database connection (`DB_HOST`: VM = `localhost`, Docker = `quiz-db`, Kubernetes = `quiz-db`, Hybrid = the VM IP) |
| `SECRET_KEY` | signs the session cookies; use a long random value |
| `FLASK_ENV`, `LOG_LEVEL`, `SESSION_COOKIE_SECURE` | runtime mode, logging, set `true` only behind HTTPS |
| `ADMIN_USERNAME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` | administrator created by `database/seed.py` (never overwritten) |
| `SEED_STUDENT_PASSWORD`, `SEED_SAMPLE_DATA`, `RUN_DB_INIT` | sample student `student1` and two sample quizzes |
| `APP_PORT` | host port published by Docker Compose (default 8080) |

There are no hard-coded passwords. Generate values, for example:
`python -c "import secrets; print(secrets.token_hex(32))"`.

## Run it

### Stage 2: containers (Windows or Linux, quickest start)

```
copy .env.example .env          (cp on Linux; then edit the passwords and SECRET_KEY)
docker compose up -d --build
docker compose ps               (both containers: healthy)
curl localhost:8080/api/ready   ({"database":"up","status":"ready"})
```

Open http://localhost:8080. Persistence test: note the row count with
`docker exec quiz-db psql -U quizuser -d quizdb -c "select count(*) from quiz_attempts;"`, run `docker compose down` and
`docker compose up -d`, and check that the count is unchanged. Never add `-v` to `down` (it deletes the volume).

### Stage 1: virtual machine (Ubuntu, VMware or VirtualBox)

1. Create the VM (we used 4 GB RAM, 2 vCPUs, 40 GB disk, NAT) and install Ubuntu and OpenSSH. Copy the project from the host
   without secrets: `tar --exclude=.env --exclude=*.zip -czf quiz.tgz .` then `scp quiz.tgz user@VM_IP:~/` and extract it.
2. `sudo apt install -y postgresql postgresql-contrib nginx curl`
3. **Python 3.12.** On Ubuntu 26.04 the default Python is 3.14, which cannot run the pinned dependencies, and 3.12 is not in
   the repositories. Install it with `uv` into a shared location:
   ```
   curl -LsSf https://astral.sh/uv/install.sh | sudo env UV_INSTALL_DIR=/usr/local/bin UV_NO_MODIFY_PATH=1 sh
   sudo env UV_PYTHON_INSTALL_DIR=/opt/uv-python uv python install 3.12
   ```
4. Application user and files (runtime files only):
   ```
   sudo useradd --system --home /opt/online-quiz-system --shell /usr/sbin/nologin quiz
   sudo mkdir -p /opt/online-quiz-system/backend
   sudo cp -r backend/app backend/run.py backend/requirements.txt /opt/online-quiz-system/backend/
   sudo cp -r database frontend /opt/online-quiz-system/
   sudo env UV_PYTHON_INSTALL_DIR=/opt/uv-python uv venv --python 3.12 /opt/online-quiz-system/venv
   sudo uv pip install --python /opt/online-quiz-system/venv/bin/python -r /opt/online-quiz-system/backend/requirements.txt
   ```
5. Database and settings (random passwords, file readable only by root and the service user):
   ```
   DBPASS=$(openssl rand -hex 12); SECRET=$(openssl rand -hex 32)
   sudo -u postgres psql -c "CREATE USER quizuser WITH PASSWORD '$DBPASS';"
   sudo -u postgres psql -c "CREATE DATABASE quizdb OWNER quizuser;"
   ```
   Write `/etc/quiz-app.env` with the variables from `.env.example` (`DB_HOST=localhost`), then
   `sudo chown root:quiz /etc/quiz-app.env && sudo chmod 640 /etc/quiz-app.env && sudo chown -R quiz:quiz /opt/online-quiz-system`.
6. Service and web server:
   ```
   sudo cp vm/quiz-app.service /etc/systemd/system/ && sudo systemctl daemon-reload && sudo systemctl enable --now quiz-app
   sudo mkdir -p /var/www/quiz && sudo cp -r frontend/. /var/www/quiz/
   sudo cp nginx/nginx.conf /etc/nginx/sites-available/quiz && sudo ln -sf /etc/nginx/sites-available/quiz /etc/nginx/sites-enabled/quiz
   sudo rm -f /etc/nginx/sites-enabled/default && sudo nginx -t && sudo systemctl reload nginx
   ```
7. From the host browser open `http://VM_IP/` and log in.

### Stage 3: Kubernetes (minikube on Windows, PowerShell)

```
minikube start --driver=docker --cpus=2 --memory=3072
docker compose build                       (or docker build -t quiz-app:latest .)
minikube image load quiz-app:latest        (the Deployment uses imagePullPolicy: Never)
kubectl apply -f k8s/configmap.yaml
$db=[guid]::NewGuid().ToString('N').Substring(0,24)
$secret=[guid]::NewGuid().ToString('N')+[guid]::NewGuid().ToString('N')
$admin='Quiz'+[guid]::NewGuid().ToString('N').Substring(0,12)+'1'
$stud='Quiz'+[guid]::NewGuid().ToString('N').Substring(0,12)+'1'
kubectl create secret generic quiz-secret "--from-literal=DB_USER=quizuser" "--from-literal=DB_PASSWORD=$db" "--from-literal=SECRET_KEY=$secret" "--from-literal=ADMIN_PASSWORD=$admin" "--from-literal=SEED_STUDENT_PASSWORD=$stud"
kubectl apply -f k8s/postgres.yaml
kubectl rollout status deployment/quiz-db
kubectl apply -f k8s/deployment.yaml -f k8s/service.yaml
kubectl rollout status deployment/quiz-app
minikube service quiz-app --url            (keep this terminal open; use the printed address)
```

Print `$admin` and `$stud` once and keep them private; they are the admin and `student1` passwords of this cluster.

* **Self-healing:** `kubectl delete pod POD_NAME`, then `kubectl get pods -l app=quiz-app` shows a replacement.
* **Scaling:** `kubectl scale deployment quiz-app --replicas=4`, then back with `--replicas=2`.
* **Persistence:** `kubectl delete pod -l app=quiz-db`; the PVC keeps the data.

### Stage 4: hybrid (database on the VM, application on Kubernetes)

On the VM (replace the network with your VM network):

```
PGVER=$(ls /etc/postgresql)
echo "listen_addresses = '*'" | sudo tee /etc/postgresql/$PGVER/main/conf.d/quiz.conf
echo "host quizdb quizuser 192.168.66.0/24 scram-sha-256" | sudo tee -a /etc/postgresql/$PGVER/main/pg_hba.conf
sudo systemctl restart postgresql
sudo systemctl stop quiz-app          (so only the Kubernetes application uses the database)
```

On Windows (replace `VM_IP`):

```
Test-NetConnection VM_IP -Port 5432
kubectl run pg-test --rm -it --restart=Never --image=postgres:16-alpine -- pg_isready -h VM_IP -p 5432
kubectl delete deployment quiz-db ; kubectl delete service quiz-db      (the PVC is kept)
```

Update `quiz-secret` so that `DB_PASSWORD` is the password of the **VM database** (recreate it as in Stage 3, using that
value), then:

```
(Get-Content k8s\hybrid\configmap-hybrid.yaml) -replace 'REPLACE_WITH_VM_IP','VM_IP' | kubectl apply -f -
kubectl rollout restart deployment/quiz-app
kubectl rollout status deployment/quiz-app
kubectl logs deploy/quiz-app --tail=40
```

Log in with the **VM's** `student1` password: the attempts stored on the VM appear. Delete the application Pods
(`kubectl delete pods -l app=quiz-app`) and the data is still there. The database sees the client as the host address on the
VM network, not the Pod address.

## Benchmark Results

All results below were collected on the same Windows 11 machine. Start-up values are the **median of three runs**, measured
until `/api/ready` returns HTTP 200. The exact procedure and measurement definitions are documented in
[MEASUREMENTS.md](MEASUREMENTS.md).

### 1. Performance and resource usage

| Measure | Virtual Machine | Containers | Kubernetes | Hybrid |
|---|---:|---:|---:|---:|
| **Start-up time** | **3.93 s** | 8.49 s | 13.0 s | 6.9 s* |
| **Service disk usage** | **~256 MB** | ~701 MB | ~699 MB | ~343 MB |
| **Idle memory** | ~161 MiB (1 copy) | ~135 MiB (1 copy) | 230–245 MiB (2 replicas) | ~243 MiB (2 Pods + VM DB) |

\* Hybrid start-up measures the application tier only; restarting PostgreSQL on the VM takes 2.47 s.

#### Start-up time

![Start-up time comparison](charts/01_startup_time.png)

#### Idle memory usage

![Total idle memory comparison](charts/02_idle_memory_total.png)

![Memory per application instance](charts/03_memory_per_application_instance.png)

> **Memory comparison note:** The measurements use different tools (PSS on the VM, `docker stats`, and `kubectl top`).
> Kubernetes and Hybrid run two application Pods, while the VM and Containers measurements use one application instance.
> Treat these figures as indicative comparisons rather than exact like-for-like measurements.

#### Disk usage

![Service disk usage comparison](charts/04_service_disk_usage.png)

![Platform disk overhead comparison](charts/05_platform_disk_overhead.png)

> Platform overhead includes the VM guest disk and Kubernetes node/system files. Docker Desktop platform overhead was not measured.

### 2. Resilience and recovery

| Scenario | Virtual Machine | Containers | Kubernetes | Hybrid |
|---|---|---|---|---|
| Application process / Pod failure | Nginx returns 502; systemd restarts the process in 4.76 s | Container remains `Exited` after `docker kill` | Pod replaced in up to 7.4 s; service keeps answering | Application Pods are recreated |
| Database outage | Not separately timed in this scenario | Not separately timed in this scenario | Not separately timed in this scenario | Service recovers in about 13 s after PostgreSQL on the VM returns |
| Data persistence | Data survives PostgreSQL and application restart | Named volume preserves data across `down` / `up` | PVC preserves data after database Pod deletion | Data remains on the VM database after application Pods are deleted |

![Failure recovery comparison](charts/06_failure_recovery.png)

#### Operational capability matrix

| Capability | Virtual Machine | Containers | Kubernetes | Hybrid |
|---|:---:|:---:|:---:|:---:|
| Restarts itself after a crash | Yes | No | Yes | Yes |
| Keeps answering while one copy fails | No | No | Yes | Partial* |
| Scales to four copies with one command | No | No | Yes | Yes |
| Keeps data when the application is removed | Yes | Yes | Yes | Yes |

![Resilience and operational capabilities](charts/07_resilience_capability_matrix.png)

\* Hybrid application Pods recover automatically, but the service still depends on PostgreSQL running on the VM.

### 3. Scaling to four application copies

| Deployment | Effort | Time to four copies | Memory / Result |
|---|---|---:|---|
| Virtual Machine | Six manual steps, two files | Not timed precisely | ~461 MiB |
| Containers | Scaling command rejected because of fixed `container_name` | Not achieved | N/A |
| Kubernetes | One command | 7.6 s | ~456 MiB; 4/4 Pods ready |
| Hybrid | One command | 7 s | ~450 MiB; 4/4 Pods ready, using PostgreSQL on the VM |

![Four-copy scaling comparison](charts/08_four_copies_comparison.png)

### 4. Key observations

- **Virtual Machine** had the shortest measured start-up time and the lowest service disk usage, but scaling required manual configuration.
- **Containers** provided a straightforward two-container deployment and persistent storage, but the current Compose configuration did not support `--scale` because of its fixed `container_name`.
- **Kubernetes** had the longest start-up time in this benchmark, but provided Pod self-healing, continued service during one application Pod failure, and one-command scaling.
- **Hybrid** combined Kubernetes application scaling and recovery with a PostgreSQL database hosted on the VM. The database remained a dependency and its outage interrupted the service.

> **How to display the charts:** Copy the `charts/` folder from the accompanying chart-assets ZIP into the repository root, alongside this `README.md`.
> Keep the filenames unchanged so the image links above render correctly on GitHub.

Measurement procedures: [MEASUREMENTS.md](MEASUREMENTS.md). See also [ARCHITECTURE.md](ARCHITECTURE.md) for deployment diagrams and [TESTING.md](TESTING.md) for test details.

## Tests

```
cd backend
export TEST_DB_PASSWORD=...        (an empty database quiz_test owned by quizuser must exist)
python -m pytest -q
```

The suite (92 tests: grading, validation, configuration, API and database models) passed against PostgreSQL 16 with
Python 3.12. Browser tests: `tests/frontend/test_frontend_e2e.py` (see [TESTING.md](TESTING.md)).

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `SECRET_KEY is not set` | variables not exported or `env_file` missing |
| `Database not reachable ... connection refused` | wrong `DB_HOST` or port, PostgreSQL stopped, or in Hybrid `listen_addresses` and `pg_hba.conf` not configured |
| `password authentication failed` | credentials differ from the database role. With Docker the password is fixed when the volume is first created |
| `no pg_hba.conf entry for host X` | add a rule for the address X shown in the message (Hybrid) |
| `pip` fails to install psycopg2-binary on Ubuntu 26.04 | default Python 3.14 is not supported by the pinned versions; use Python 3.12 (Stage 1, step 3) |
| Pod `ErrImageNeverPull` | image not loaded: `minikube image load quiz-app:latest` |
| Pods `0/1` in Hybrid | readiness fails while PostgreSQL on the VM is down; they recover by themselves when it returns |
| `kubectl top` says Metrics API not available | `minikube addons enable metrics-server` and wait a few minutes |
| Cannot reach the NodePort on Windows | use `minikube service quiz-app --url` and keep the terminal open |
| `docker compose up --scale quiz-app=4` rejected | the service has a fixed `container_name` |
| Nginx 502 on the VM | gunicorn is not running: `sudo systemctl status quiz-app` |

## Security notes

Passwords hashed with scrypt; the role is never accepted from clients; admin routes are checked on the server; correct answers
are not sent before submission; grading runs on the server in one transaction; HttpOnly, SameSite=Lax session cookies;
parameterised ORM queries; the frontend builds the DOM with `textContent`; secrets come only from environment variables or a
Kubernetes Secret and are never committed; the container runs as a non-root user.

## Known limitations

No login rate limiting, e-mail verification or password reset; one correct answer per question; no HTTPS termination in this
repository (a firewall is not enabled on the lab VM); sessions last until the browser closes; deleting a quiz deletes its
attempts; the schema is created with `create_all` (no migration tool); the hybrid database rule allows a whole lab network.
