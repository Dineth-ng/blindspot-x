<div align="center">
# 🛡️ BlindSpot-X
 
### Enterprise Security Detection Assurance and Intelligence Platform
 
*No alerts doesn't always mean secure. Sometimes it means your tools are blind.*
 
![Status](https://img.shields.io/badge/status-in%20development-orange)
![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react&logoColor=black)
![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-1A73E8)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-red)
![License](https://img.shields.io/badge/license-MIT-green)
 
</div>
---
 
## 🔍 What is BlindSpot-X?
 
BlindSpot-X tests whether an organization's security tools can **actually detect** attacks.
 
It runs controlled attack simulations in an isolated lab, compares the **expected alerts** with the **actual SIEM alerts**, and when an attack is missed, diagnoses **why** it was missed and checks whether the fix works.
 
```mermaid
flowchart LR
    A[🎯 Simulate attack] --> B[📥 Collect logs]
    B --> C[🚨 SIEM alerts]
    C --> D{Detected?}
    D -- Yes --> E[✅ Record latency]
    D -- No --> F[🔎 Find root cause]
    F --> G[🛠️ Recommend fix]
    G --> A
```
 
---
 
## 🏗️ Architecture
 
```mermaid
flowchart TD
    subgraph LAB[Isolated lab]
        SIM[Attack simulation<br/>CALDERA, Atomic Red Team]
        END[Endpoints<br/>Sysmon + Wazuh agent]
        NET[Network<br/>Suricata IDS]
    end
    SIM --> END
    SIM --> NET
    END --> SIEM[Wazuh + OpenSearch]
    NET --> SIEM
    SIM -- expected alerts --> ENG
    SIEM -- actual alerts --> ENG[BlindSpot-X engine<br/>FastAPI]
    ENG --> DB[(PostgreSQL)]
    ENG --> GRAPH[Incident graph<br/>NetworkX / Neo4j]
    ENG --> UI[React dashboard]
    UI --> REP[HTML / PDF reports]
```
 
---
 
## ✨ Modules
 
| # | Module | What it does |
|---|---|---|
| 01 | 🎯 **Automated validation** | Runs simulations and compares expected vs actual alerts |
| 02 | 🔎 **Root cause analysis** | Finds *where* in the pipeline detection failed |
| 03 | 🕸️ **Incident reconstruction** | Graph of users, hosts, events, alerts and missing evidence |
| 04 | 🔁 **Detection regression testing** | Re-runs tests automatically when rules change (GitHub Actions) |
| 05 | 📊 **Resilience scoring** | Coverage, latency, false positives, investigation time |
| 06 | 🤖 **AI assistant** *(optional)* | Evidence-linked incident summaries; never invents facts |
 
### Root cause categories
 
| Symptom | Diagnosis |
|---|---|
| Endpoint agent stopped | `telemetry_failure` |
| Event recorded but not forwarded | `ingestion_failure` |
| Log received but parsed wrongly | `normalization_failure` |
| No matching detection rule | `coverage_gap` |
| Alert generated but not escalated | `response_failure` |
| Alert arrives too late | `latency_problem` |
 
---
 
## 📁 Repository structure
 
```
blindspot-x/
├── engine/            # FastAPI backend: correlation, root cause, scoring
│   ├── app/
│   │   ├── correlation/
│   │   ├── rootcause/
│   │   ├── scoring/
│   │   ├── main.py
│   │   └── models.py
│   ├── tests/
│   ├── Dockerfile
│   └── requirements.txt
├── detections/
│   └── sigma/         # Sigma detection rules
├── lab/               # Wazuh, Sysmon, Suricata configs and simulations
│   ├── wazuh/
│   ├── sysmon/
│   ├── suricata/
│   ├── simulations/
│   └── docs/network.md
├── dashboard/         # React + TypeScript UI
├── docs/              # Architecture, meeting notes, reports
├── .github/           # CI workflows, templates, CODEOWNERS
├── docker-compose.yml
└── README.md
```
 
---
 
## 🧰 Tech stack
 
| Layer | Technology |
|---|---|
| Backend | Python, FastAPI |
| Frontend | React, TypeScript |
| SIEM | Wazuh |
| Endpoint / network | Sysmon, Suricata |
| Log analytics | OpenSearch |
| Database | PostgreSQL |
| Graphs | NetworkX / Neo4j |
| Frameworks | MITRE ATT&CK, Sigma |
| Infrastructure | Docker, VirtualBox |
| CI/CD | GitHub Actions |
 
---
 
## 🚀 Getting started
 
### Prerequisites
- Python 3.12+, Node.js 20+, Docker, Git
- VirtualBox with **16 GB+ RAM** on the host (for the lab)
### Run the engine
```bash
git clone https://github.com/<your-username>/blindspot-x.git
cd blindspot-x/engine
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```
Open http://localhost:8000/health → `{"status": "ok"}`
API docs: http://localhost:8000/docs
 
### Run with Docker
```bash
docker compose up --build
```
 
### Run tests
```bash
cd engine
PYTHONPATH=. pytest -q
```
 
---
 
## 🖥️ Lab network
 
| VM | Role | IP |
|---|---|---|
| DC01 | Windows Server: Active Directory | 192.168.56.10 |
| WIN10-01 | Windows 10 + Sysmon + Wazuh agent | 192.168.56.20 |
| WAZUH01 | Ubuntu: Wazuh + OpenSearch | 192.168.56.30 |
| ATTACK01 | Attacker / CALDERA | 192.168.56.40 |
 
All VMs use a **host-only** network with no internet access during simulations.
 
---
 
## 🗺️ Roadmap
 
```mermaid
gantt
    dateFormat X
    axisFormat W%s
    section Build
    Plan and research          :1, 3
    Lab + engine design        :2, 5
    SIEM + backend API         :4, 7
    Simulations + comparison   :6, 9
    Root cause analysis        :8, 11
    Dashboard + graph          :10, 13
    CI regression + scoring    :12, 14
    section Finish
    AI assistant (optional)    :13, 15
    Testing and evaluation     :14, 16
    Report and demo            :15, 17
```
 
- [ ] Week 2: Repo, lab design, data model
- [ ] Week 6: First attack detected / missed end-to-end
- [ ] Week 10: Root cause diagnosis working
- [ ] Week 13: Dashboard, graph, CI regression tests
- [ ] Week 16: Evaluation, report, demo
---
 
## 🤝 Contributing workflow
 
```mermaid
flowchart LR
    I[Pick an issue] --> B[Create feature/* branch]
    B --> C[Commit + push]
    C --> P[Pull request to develop]
    P --> R[Review by teammate]
    R --> M[Merge]
    M -. milestone .-> MAIN[main]
```
 
- Branches: `feature/engine-*` and `feature/lab-*`
- Every PR needs **1 review** from the other team member
- Commit style: `feat:`, `fix:`, `docs:`, `test:`, `chore:`
---
 
## 👥 Team
 
| Member | Role | Owns |
|---|---|---|
| **You** | Detection analysis and backend | `engine/`, `detections/` |
| **Dineth** | Lab infrastructure and integration | `lab/`, `dashboard/`, `.github/` |
 
Both: research, testing, peer review, documentation, final demo.
 
---
 
## ⚠️ Safety and ethics
 
- All attack simulations run **only** inside the isolated lab.
- No real company systems, credentials or personal data are used.
- This project is for **defensive research and education**.
---
 
## 📚 References
 
- [MITRE ATT&CK](https://attack.mitre.org/)
- [MITRE CALDERA](https://caldera.mitre.org/)
- [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)
- [Wazuh documentation](https://documentation.wazuh.com/)
- [Sigma rules](https://github.com/SigmaHQ/sigma)
- [Sysmon](https://learn.microsoft.com/sysinternals/downloads/sysmon)
- [Suricata](https://suricata.io/)
---
 
## 📄 License
 
MIT. See [LICENSE](LICENSE).
 
