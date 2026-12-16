# EV Fleet Monitor — Version-Controlled DevOps Project (Task 4)

A real-time multi-vehicle Electric Vehicle (EV) telemetry platform built with **Node.js, Express, and WebSockets**, containerized with **Docker**, validated via **GitHub Actions CI**, and managed using **GitFlow version-control best practices**.

---

## Project Objectives & Deliverables

- **Repository:** `https://github.com`
- **Branching Model:** `main` (production), `dev` (integration), and isolated `feature/*` branches
- **Merge Strategy:** Code review and integration enforced via GitHub Pull Requests (`feature/*` -> `dev` -> `main`)
- **Hygiene & Versioning:** Configured `.gitignore`, `.dockerignore`, and annotated semantic release tags (`v2.1.0`)
- **Documentation:** Full architecture in `README.md` and step-by-step Git command log in `WORKFLOW.md`

---

## Repository Structure

```text
Git-practice-Task-4-/
├── .github/
│   └── workflows/
│       └── ci.yml            # GitHub Actions CI pipeline (Node syntax, /health check, Docker build)
├── backend/
│   ├── package.json          # Node.js dependencies (express, ws, cors)
│   ├── package-lock.json     # Locked dependency tree
│   └── server.js             # REST API, WebSocket broadcaster, and telemetry simulator
├── frontend/
│   └── public/
│       └── index.html        # Live WebSocket EV Fleet telemetry dashboard
├── .dockerignore             # Excludes node_modules, .git, and logs from Docker image
├── .gitignore                # Excludes dependencies, .env secrets, and build artifacts from Git
├── Dockerfile                # Multi-stage Alpine container with built-in /health probe
├── README.md                 # Project overview, API reference, and setup guide
└── WORKFLOW.md               # Complete Git workflow, branching, PR, and tagging documentation
```

---

## API & WebSocket Endpoints

### Health & Analytics (DevOps Endpoints)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Returns service health status, uptime, version, and active WebSocket clients |
| `GET` | `/api/analytics` | Returns fleet-wide summary (total/active/overspeed vehicles, average battery, total distance) |
| `POST` | `/api/fleet/emergency-stop` | Immediately halts all moving vehicles and broadcasts danger alerts |

### Fleet & Vehicle Telemetry
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/vehicles` | Lists all registered EVs and their live telemetry |
| `POST` | `/api/vehicles` | Registers a new vehicle (`{ "id": "F", "name": "Lucid Air" }`) |
| `GET` | `/api/vehicles/:id` | Retrieves state for a specific vehicle (`A`–`E`) |
| `POST` | `/api/vehicles/:id/speed` | Updates vehicle speed (`0–250` km/h) |
| `POST` | `/api/vehicles/:id/limit` | Sets vehicle speed limit (`20–150` km/h) |
| `POST` | `/api/vehicles/:id/mode` | Switches drive mode (`eco`, `normal`, `sport`) |
| `POST` | `/api/vehicles/:id/charging` | Toggles charging state (`{ "charging": true }`) |
| `POST` | `/api/vehicles/:id/reset` | Resets trip distance, duration, and alert history |
| `GET` | `/api/alerts` | Fetches recent fleet-wide overspeed and low-battery alerts |

### WebSocket Stream
- **URL:** `ws://localhost:3000`
- **Events:** Broadcasts `fleet` (every 2s), `state` (per-vehicle updates), and `alert` (real-time warnings).

---

## Quick Start

### Run Locally with Node.js
```bash
cd backend
npm install
npm start
# Open http://localhost:3000 in your browser
```

### Run with Docker
```bash
docker build -t ev-fleet-monitor:v2.1.0 .
docker run -d -p 3000:3000 --name ev-fleet ev-fleet-monitor:v2.1.0

# Verify health endpoint
curl http://localhost:3000/health
```

---

## Documentation Index
- See **[WORKFLOW.md](./WORKFLOW.md)** for the complete step-by-step Git commands, branching diagram, Pull Request history, and release tagging steps executed for Task 4.
