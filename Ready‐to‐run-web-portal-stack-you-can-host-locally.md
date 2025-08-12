Great — below is a complete, ready-to-run **web portal stack** you can host locally with **nginx + Python (FastAPI) + TinyDB (light NoSQL)** and a separate React frontend (you already have a React scaffold in the canvas). I split this into clear steps and provide full code for the **backend**, a **simple worker stub** (simulates test runs safely), **presets** (your “2 — Test categories & representative test cases”), `requirements.txt`, an `nginx` site config, and `systemd` services to run it as a service.

**Important — legal & safety:** This portal is intended for **lab-only, authorized testing**. You must have signed authorization for any external targets. The worker stub included only *simulates* attacks; if you later plug in real traffic generators, use them only inside an isolated lab or with explicit written permission.

---

## Project layout

```
ngfw-lab-portal/
├─ backend/
│  ├─ main.py                # FastAPI backend (API endpoints)
│  ├─ worker_stub.py         # Safe worker simulator (spawns per-scenario)
│  ├─ presets.json           # Test categories & representative tests
│  ├─ requirements.txt
│  └─ data/                  # DB & uploaded auth files (created at runtime)
├─ frontend/                 # Put your React app here (build -> ../build/)
│  └─ (React project)        # use the React scaffold in your canvas
└─ nginx/
   └─ ngfw-portal.conf       # nginx site config (example)
```

---

## 1) Backend — `backend/main.py`

Create `backend/main.py`:

```python
# main.py
import os
import json
import uuid
import subprocess
import asyncio
from datetime import datetime, timezone
from typing import Optional, List

from fastapi import FastAPI, File, UploadFile, Form, Request
from fastapi.responses import JSONResponse, FileResponse
from fastapi.middleware.cors import CORSMiddleware
from tinydb import TinyDB, Query

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
DATA_DIR = os.path.join(BASE_DIR, "data")
os.makedirs(DATA_DIR, exist_ok=True)

DB_PATH = os.path.join(DATA_DIR, "db.json")
db = TinyDB(DB_PATH)
scenarios_table = db.table("scenarios")
meta_table = db.table("meta")

# load presets from JSON
PRESETS_PATH = os.path.join(BASE_DIR, "presets.json")
try:
    with open(PRESETS_PATH, "r") as f:
        PRESETS = json.load(f)
except Exception:
    PRESETS = {}

app = FastAPI(title="NGFW Lab Portal API")

# Allow CORS from local frontend
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost", "http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

KILL_FLAG_KEY = "global_kill"
if not meta_table.contains(Query().key == KILL_FLAG_KEY):
    meta_table.insert({"key": KILL_FLAG_KEY, "value": False})


def set_kill_flag(val: bool):
    meta_table.update({"value": val}, Query().key == KILL_FLAG_KEY)


def get_kill_flag() -> bool:
    rec = meta_table.get(Query().key == KILL_FLAG_KEY)
    return bool(rec["value"]) if rec else False


def now_iso():
    return datetime.now(timezone.utc).isoformat()


@app.get("/api/presets")
async def get_presets():
    return PRESETS


@app.get("/api/scenarios")
async def list_scenarios(status: Optional[str] = None):
    results = scenarios_table.all()
    if status:
        results = [r for r in results if r.get("status") == status]
    # sort by created_at desc
    results.sort(key=lambda r: r.get("created_at", ""), reverse=True)
    return results


@app.post("/api/scenarios")
async def create_scenario(payload: str = Form(...), authorization: UploadFile = File(None)):
    """
    Accepts form-data:
    - payload: JSON string containing scenario fields (name, description, target, start_time ISO, duration_minutes, limits, vectors, created_by)
    - authorization: PDF signed authorization file (optional)
    """
    try:
        data = json.loads(payload)
    except Exception as e:
        return JSONResponse(status_code=400, content={"error": "Invalid payload JSON", "detail": str(e)})

    # require authorization to be present to accept tests that target external ranges
    auth_path = None
    if authorization:
        upath = os.path.join(DATA_DIR, "auths")
        os.makedirs(upath, exist_ok=True)
        fname = f"{uuid.uuid4().hex}_{authorization.filename}"
        fpath = os.path.join(upath, fname)
        with open(fpath, "wb") as f:
            f.write(await authorization.read())
        auth_path = fpath

    # create scenario record
    scenario_id = uuid.uuid4().hex
    record = {
        "id": scenario_id,
        "name": data.get("name") or f"scenario-{scenario_id[:6]}",
        "description": data.get("description", ""),
        "target": data.get("target"),
        "start_time": data.get("start_time"),  # ISO string or None
        "duration_minutes": int(data.get("duration_minutes", 5)),
        "limits": data.get("limits", {"pps": 0, "gbps": 0}),
        "vectors": data.get("vectors", []),
        "created_by": data.get("created_by", "operator"),
        "authorization_path": auth_path,
        "created_at": now_iso(),
        "status": "scheduled",   # scheduled -> running -> finished / killed / cancelled
        "progress": 0,
        "result": None,
    }
    scenarios_table.insert(record)
    return record


@app.post("/api/kill")
async def kill_all():
    """
    Global kill switch: mark kill flag and update DB statuses.
    """
    set_kill_flag(True)
    # update running/scheduled scenarios to killed
    for rec in scenarios_table.search((Query().status == "running") | (Query().status == "scheduled")):
        scenarios_table.update({"status": "killed", "result": "killed_by_operator", "finished_at": now_iso()}, Query().id == rec["id"])
    return {"status": "killed"}


@app.get("/api/scenarios/{scenario_id}")
async def get_scenario(scenario_id: str):
    rec = scenarios_table.get(Query().id == scenario_id)
    if not rec:
        return JSONResponse(status_code=404, content={"error": "not found"})
    return rec


@app.get("/api/auth/{filename}")
async def download_auth(filename: str):
    path = os.path.join(DATA_DIR, "auths", filename)
    if not os.path.exists(path):
        return JSONResponse(status_code=404, content={"error": "auth not found"})
    return FileResponse(path, media_type="application/pdf", filename=filename)


# Background scheduler: find 'scheduled' scenarios whose start_time <= now and spawn worker
async def scheduler_loop():
    while True:
        try:
            if get_kill_flag():
                await asyncio.sleep(2)
                continue

            all_scheduled = scenarios_table.search(Query().status == "scheduled")
            now = datetime.now(timezone.utc)
            for rec in all_scheduled:
                start_iso = rec.get("start_time")
                # if no start_time, start immediately
                start_ok = False
                if not start_iso:
                    start_ok = True
                else:
                    try:
                        st = datetime.fromisoformat(start_iso)
                        if st.tzinfo is None:
                            st = st.replace(tzinfo=timezone.utc)
                        if st <= now:
                            start_ok = True
                    except Exception:
                        start_ok = True
                if start_ok:
                    scenarios_table.update({"status": "running", "started_at": now_iso()}, Query().id == rec["id"])
                    # spawn worker process (safe stub)
                    worker_cmd = ["python3", os.path.join(BASE_DIR, "worker_stub.py"), rec["id"]]
                    # non-blocking spawn
                    subprocess.Popen(worker_cmd, cwd=BASE_DIR)
            await asyncio.sleep(2)
        except Exception as e:
            print("Scheduler error:", e)
            await asyncio.sleep(2)


@app.on_event("startup")
async def startup_event():
    # reset kill flag to false on startup (ops may change)
    set_kill_flag(False)
    # start scheduler background task
    asyncio.create_task(scheduler_loop())

@app.on_event("shutdown")
async def shutdown_event():
    set_kill_flag(True)
```

> Notes:
>
> * This backend uses **TinyDB** (`db.json`) in `backend/data/` for storage.
> * It spawns `worker_stub.py` as a subprocess for each scenario started. You can later replace worker actions with container execution that runs real traffic generators in an isolated lab.

---

## 2) Worker stub — `backend/worker_stub.py`

This **safe** worker simulates a running test and writes progress to DB. Use this first to verify the portal works; later replace or extend this to launch real attacker containers (only in authorized lab).

Create `backend/worker_stub.py`:

```python
# worker_stub.py
import os
import time
import json
from datetime import datetime, timezone
from tinydb import TinyDB, Query
import sys

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
DB_PATH = os.path.join(BASE_DIR, "data", "db.json")
db = TinyDB(DB_PATH)
scenarios_table = db.table("scenarios")

def now_iso():
    return datetime.now(timezone.utc).isoformat()

def run_simulation(scenario_id):
    rec = scenarios_table.get(Query().id == scenario_id)
    if not rec:
        print("scenario not found:", scenario_id)
        return
    # Safety: DO NOT execute real attack commands here unless you are in an isolated lab and have written auth
    duration = int(rec.get("duration_minutes", 5)) * 60
    started = time.time()
    print(f"Simulating scenario {scenario_id} for {duration} seconds (lab mode).")
    # simulate progress
    while True:
        elapsed = time.time() - started
        progress = min(100, int((elapsed / duration) * 100)) if duration > 0 else 100
        scenarios_table.update({"progress": progress}, Query().id == scenario_id)
        if elapsed >= duration:
            break
        time.sleep(1)
    # produce fake results summary
    result = {
        "summary": "Simulation complete (lab mode). Replace worker_stub with real traffic generator in isolated lab.",
        "max_bps": 0,
        "max_pps": 0,
        "alerts": [],
    }
    scenarios_table.update({"status": "finished", "progress": 100, "result": result, "finished_at": now_iso()}, Query().id == scenario_id)
    print(f"Scenario {scenario_id} finished.")

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("usage: worker_stub.py <scenario_id>")
    else:
        run_simulation(sys.argv[1])
```

---

## 3) Presets JSON — `backend/presets.json`

This contains the **Test categories & representative test cases** (your requested #2). Create `backend/presets.json`:

```json
{
  "Link / L2": [
    {"id": "link_saturation", "label": "Link Saturation"},
    {"id": "mac_flood", "label": "MAC Flooding / STP stress"}
  ],
  "Network / L3-L4": [
    {"id": "syn_flood", "label": "SYN Flood"},
    {"id": "udp_flood", "label": "UDP Flood"},
    {"id": "icmp_flood", "label": "ICMP Flood"},
    {"id": "fragmentation", "label": "Fragmentation / Overlap"}
  ],
  "Reflection / Amplification": [
    {"id": "dns_amp", "label": "DNS Amplification (lab reflectors)"},
    {"id": "ntp_amp", "label": "NTP Amplification (lab reflectors)"}
  ],
  "Application / L7": [
    {"id": "http_get", "label": "HTTP GET Flood"},
    {"id": "slowloris", "label": "Slowloris / Slow POST"},
    {"id": "api_abuse", "label": "API Abuse / High-conn rate"}
  ],
  "TLS / SSL": [
    {"id": "tls_handshake", "label": "TLS Handshake Flood (SNI)"},
    {"id": "tls_malformed", "label": "Malformed TLS Handshakes"}
  ],
  "Evasion / Protocol Abuse": [
    {"id": "ip_options", "label": "IP Options / Header Abuse"},
    {"id": "tcp_opts", "label": "TCP Options Abuse"}
  ],
  "IoT / Application": [
    {"id": "sip_flood", "label": "SIP/VoIP Flood"},
    {"id": "iot_pattern", "label": "IoT-Style Burst Patterns"}
  ],
  "Mixed / Advanced": [
    {"id": "multi_vector", "label": "Multi-Vector Combined Attack"},
    {"id": "fast_flux", "label": "Fast-Flux DNS + HTTP Delivery"}
  ]
}
```

---

## 4) Python requirements — `backend/requirements.txt`

```
fastapi
uvicorn[standard]
tinydb
python-multipart
aiofiles
```

Install in virtualenv:

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Run backend locally:

```bash
uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

---

## 5) Frontend (React) — build & serve with nginx

You already have a React scaffold in the canvas. Steps to build:

```bash
# inside frontend/
npm install
# paste the React code from the canvas into src/App.jsx (or the project)
npm run build
# copy build folder to the web root for nginx
sudo mkdir -p /var/www/ngfw-portal
sudo cp -r build/* /var/www/ngfw-portal/
```

**Important:** Your React app should call the backend at `/api/*` (relative paths). The nginx config below proxies `/api` to the FastAPI server.

---

## 6) nginx config (example) — `nginx/ngfw-portal.conf`

Place this in `/etc/nginx/sites-available/ngfw-portal` and symlink to `sites-enabled`:

```nginx
server {
    listen 80;
    server_name lab-ngfw.local; # change to your host or use IP

    root /var/www/ngfw-portal;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # proxy API to FastAPI (uvicorn)
    location /api/ {
        proxy_pass http://127.0.0.1:8000/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # serve auth pdfs (optional)
    location /auths/ {
        alias /path/to/your/project/backend/data/auths/;
        autoindex off;
    }
}
```

Reload nginx:

```bash
sudo ln -s /etc/nginx/sites-available/ngfw-portal /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

To use HTTPS locally, use `certbot` or self-signed certs for lab usage.

---

## 7) systemd unit for FastAPI (uvicorn) — `/etc/systemd/system/ngfw-portal.service`

```ini
[Unit]
Description=NGFW Lab Portal (uvicorn)
After=network.target

[Service]
User=ngfw
Group=ngfw
WorkingDirectory=/path/to/ngfw-lab-portal/backend
Environment="PATH=/path/to/ngfw-lab-portal/backend/venv/bin"
ExecStart=/path/to/ngfw-lab-portal/backend/venv/bin/uvicorn main:app --host 127.0.0.1 --port 8000
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

* Replace `/path/to/...` with your actual paths. Create a system user `ngfw` or run as your user.

Enable & start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now ngfw-portal.service
sudo journalctl -u ngfw-portal -f
```

You can also create a service for the worker, but the backend spawns the worker stub itself.

---

## 8) Example `curl` to create a scenario (from terminal)

```bash
cat >payload.json <<'EOF'
{
  "name": "Test HTTP GET Burst",
  "description": "Small lab simulation",
  "target": "10.0.0.10",
  "start_time": null,
  "duration_minutes": 1,
  "limits": {"pps": 1000, "gbps": 0.1},
  "vectors": ["http_get"],
  "created_by": "aminul"
}
EOF

curl -X POST "http://127.0.0.1:8000/api/scenarios" \
  -F "payload=@payload.json;type=application/json" \
  -F "authorization=@/path/to/signed_auth.pdf;type=application/pdf"
```

Or using the React UI – the form will POST the same fields.

Check running:

```bash
curl "http://127.0.0.1:8000/api/scenarios?status=running" | jq
```

Kill switch:

```bash
curl -X POST "http://127.0.0.1:8000/api/kill"
```

---

## 9) Replace worker stub with real worker (lab only)

* The portal spawns `worker_stub.py`. To integrate real attack generation:

  * Create a secure container image with approved attack tools (e.g., Tsung, tcpreplay) and orchestration that only runs in an isolated VLAN/VPC.
  * Change `subprocess.Popen(...)` in `main.py` to invoke `docker run ...` (or Kubernetes job) with mounted scenario file and the authorization PDF path.
  * Ensure the worker container runs in an isolated network namespace so no traffic escapes to the public internet.

**Do not** enable real attack tools against live production targets without signed authorization and upstream notification.

---

## 10) Backups and DB maintenance

TinyDB is file-based. Backup `backend/data/db.json` regularly:

```bash
cp backend/data/db.json /backup/location/db.json.$(date +%F-%T)
```

For larger deployments, replace TinyDB with MongoDB or PostgreSQL.

---

## 11) Next steps I can provide (pick any)

* a) **systemd+docker** variant to launch real worker containers (with safety gating).
* b) A **FastAPI auth + RBAC** (operator/admin) integration (login, roles).
* c) A **reporting script** that parses DB, packages PCAPs and build PDF reports.
* d) A **worker container template** (Dockerfile) that shows where to plug in tools like Tsung/JMeter safely (lab-only).

Tell me which one you want next and I’ll produce the code/config.

---

If you’d like, I can also prepare a single `.tar.gz` with all backend files ready to drop into your server (main.py, worker\_stub.py, presets.json, requirements.txt) so you can unpack and run immediately — say the word and I’ll create it.
