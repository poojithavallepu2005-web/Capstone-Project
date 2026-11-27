ForgeFlow — Calendar-Aware Smart Manufacturing Optimizer

ForgeFlow is a full-stack academic manufacturing optimizer combining three real engines:

- **Google OR-Tools CP-SAT** creates feasible schedules with job precedence, machine capacity, breaks, and maintenance.
- **Stable-Baselines3 PPO** learns a dispatch-priority and rescheduling policy in a custom Gymnasium environment.
- **SimPy** executes the schedule as a digital twin and introduces failures, absences, and rush orders.

The React dashboard provides factory configuration, a live Gantt view, disruption controls, PPO training, and baseline-versus-hybrid analytics. SQLite stores versioned scenarios.

No Kafka, Redis, Kubernetes, cloud account, or external database is required.

Quick Start on Windows

Prerequisites:**
- Python 3.12
- Node.js 22 or newer

1. Create Python virtual environment**

```powershell
py -3.12 -m venv backend\.venv
```

2. Install backend dependencies**

```powershell
backend\.venv\Scripts\python.exe -m pip install -e "backend[dev]"
```

3. Install frontend dependencies**

powershell
cd frontend
npm install
cd ..
```

4. Start the application**

```powershell
.\scripts\dev.ps1
```

Open the following URLs:

- Frontend: http://127.0.0.1:5173
- API Documentation: http://127.0.0.1:8000/docs

Click **Load demo factory**, generate the OR-Tools baseline, inject a failure in Digital Twin, and run the PPO-guided hybrid schedule.

PPO Training

The environment observation contains time, machine/job counts, padded machine state, queues, deadline pressure, and disruption state.

The `MultiDiscrete([5, 2])` action selects one of five dispatch rules and whether to reschedule.

Rewards favor completions and penalize tardiness, avoidable idle time, and schedule churn.

OR-Tools always builds the final schedule; PPO cannot violate constraints.

Run the training script:

```powershell
backend\.venv\Scripts\python.exe scripts\train_smoke.py
```

This writes `models/demo-ppo.zip`.

Training is stochastic; use the same seed and scenario when comparing runs. The application labels deterministic fallback separately when a compatible model is unavailable.

Verification

Backend tests:**

```powershell
cd backend
.venv\Scripts\python.exe -m pytest -q
.venv\Scripts\python.exe -m ruff check app tests
```

Frontend tests:**

```powershell
cd ..\frontend
npm test -- --run
npm run typecheck
npm run build
```

Docker

Run the application using Docker Compose:

```bash
docker compose up --build
```

The Compose setup contains only the frontend and backend. SQLite and PPO models use named volumes.

Architecture

```text
React/Vite UI
     |
     | REST/WebSocket
     |
   FastAPI
     |
     ├── OR-Tools CP-SAT Scheduler
     |
     ├── SimPy Digital Twin
     |
     ├── Gymnasium + PPO Policy
     |
     └── SQLite Scenario Repository
```

Project Highlights

- Intelligent job shop scheduling.
- Calendar-aware machine availability.
- Break and maintenance management.
- Reinforcement Learning-based dispatch decisions.
- Digital twin simulation.
- Dynamic rescheduling.
- Baseline-versus-hybrid performance analytics.
- Interactive React dashboard.

Project Scope

The included sample is intentionally small enough for a student laptop.

This is a research and demonstration system, not a safety controller for physical machinery.
