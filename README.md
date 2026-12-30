🚀 OpsPilot AI

AI-Powered DevOps Monitoring, Anomaly Detection, Root-Cause Analysis & Safe Remediation

OpsPilot AI is an intelligent DevOps monitoring and incident management platform designed to detect abnormal system behavior, investigate potential root causes, and recommend safe remediation actions with human approval.

The project combines machine learning, workflow orchestration, monitoring, and a web dashboard to demonstrate how AI can assist DevOps engineers in identifying and responding to application incidents.

«Project status: Under development — academic and educational prototype.»

---

🎯 Project Objectives

- Monitor application health and performance metrics.
- Detect anomalies using machine learning.
- Investigate incidents using a LangGraph workflow.
- Identify potential root causes from metrics and logs.
- Enforce action permissions through a safety policy layer.
- Require human approval before executing remediation actions.
- Display incidents and verification results in a React dashboard.
- Evaluate anomaly detection accuracy and remediation safety.

---

✨ Key Features

📊 Monitoring and Observability

- Prometheus-based metrics collection.
- Application health endpoints.
- Fault-injectable demo application.
- Foundation for monitoring CPU, memory, error rates, and latency.

🤖 Machine Learning

- Anomaly detection using Scikit-learn Isolation Forest.
- Synthetic metrics for initial experimentation.
- Evaluation using precision, recall, F1-score, and false-positive rate.

🧠 Intelligent Incident Investigation

- LangGraph-based incident workflow.
- Rule-based diagnosis using metrics and logs.
- Structured action recommendations.
- Foundation for future LLM-powered root-cause analysis.

🛡️ Safe Remediation

- Allowlisted remediation actions.
- Policy checks before action execution.
- Human approval workflow.
- Post-action health verification.
- Foundation for audit logging and persistent incident history.

🖥️ Web Dashboard

- React and TypeScript interface.
- Incident listing and status tracking.
- Anomaly scores and diagnosis display.
- Approval and verification controls.

---

🏗️ System Architecture

             ┌─────────────────────────┐
             │   Demo Application      │
             │   FastAPI + Metrics     │
             └────────────┬────────────┘
                          │
                          ▼
             ┌─────────────────────────┐
             │       Prometheus        │
             │   Metrics Collection    │
             └─────────────────────────┘

                          │
                          ▼
             ┌─────────────────────────┐
             │      FastAPI Backend    │
             │     Incident API        │
             └────────────┬────────────┘
                          │
                          ▼
             ┌─────────────────────────┐
             │   ML Anomaly Detector   │
             │  Scikit-learn Model     │
             └────────────┬────────────┘
                          │
                          ▼
             ┌─────────────────────────┐
             │   LangGraph Workflow    │
             │ Investigation & Diagnosis│
             └────────────┬────────────┘
                          │
                          ▼
             ┌─────────────────────────┐
             │    Safety Policy Layer  │
             │    Action Allowlist     │
             └────────────┬────────────┘
                          │
                          ▼
             ┌─────────────────────────┐
             │   Human Approval        │
             │   Safe Remediation      │
             └────────────┬────────────┘
                          │
                          ▼
             ┌─────────────────────────┐
             │   React Dashboard       │
             │ Incidents & Results     │
             └─────────────────────────┘
             ┘
🧰 Technology Stack
Component	Technology
Backend API	Python, FastAPI
Machine Learning	Scikit-learn, NumPy, Pandas
Workflow Orchestration	LangGraph
Monitoring	Prometheus
Demo Application	FastAPI
Containerization	Docker, Docker Compose
Frontend	React, TypeScript, Vite
Testing	Pytest, HTTPX
Version Control	Git, GitHub

📁 Project Structure
opspilot-ai/
├── .github/
│   └── workflows/
│       └── ci.yml
├── backend/
│   ├── __init__.py
│   ├── main.py
│   ├── detector.py
│   ├── workflow.py
│   ├── policies.py
│   ├── remediation.py
│   ├── schemas.py
│   └── database.py
├── demo-app/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── monitoring/
│   └── prometheus.yml
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.ts
│   └── src/
│       ├── App.tsx
│       ├── api.ts
│       ├── main.tsx
│       └── index.css
├── tests/
│   ├── test_api.py
│   ├── test_detector.py
│   ├── test_workflow.py
│   ├── test_policies.py
│   └── test_remediation.py
├── data/
│   ├── README.md
│   ├── synthetic_metrics.csv
│   └── evaluation_results.csv
├── docs/
│   ├── architecture.md
│   ├── setup.md
│   └── api.md
├── .env.example
├── .gitignore
├── docker-compose.yml
├── requirements.txt
└── README.md
Some components may remain placeholders until their implementation stage is complete.
⚙️ Prerequisites
Install the following software before running the project:
- Python 3.12
- Node.js LTS
- Git
- Docker Desktop
On Windows, ensure Python is added to PATH and Docker Desktop is running before using Docker commands.

Verify your installations:
python --version
node --version
npm --version
git --version
docker --version
docker compose version
🚀 Installation and Setup
1. Clone the repository
git clone https://github.com/YOUR-USERNAME/opspilot-ai.git
cd opspilot-ai
Replace YOUR-USERNAME with your GitHub username.
2. Create a Python virtual environment
python -m venv .venv
.venv\Scripts\activate
3. Install Python dependencies
python -m pip install --upgrade pip
pip install -r requirements.txt
4. Start the demo application and Prometheus
Ensure Docker Desktop is running, then execute this command from the project root:
docker compose up --build -d
Check container status:
docker compose ps
5. Start the FastAPI backend
Open another terminal in the project root:
.venv\Scripts\activate
python -m uvicorn backend.main:app --reload --port 8000
6. Start the React frontend
Open another terminal:
cd frontend
npm install
npm run dev
Open the local URL displayed by Vite, usually http://localhost:5173.
🌐 Service URLs
Service	URL
React Dashboard	http://localhost:5173
FastAPI Backend	http://localhost:8000
Interactive API Documentation	http://localhost:8000/docs
Demo Application	http://localhost:8001
Prometheus	http://localhost:9090
🔌 API Endpoints
Method	Endpoint	Description
GET	/api/health	Check backend health
POST	/api/analyze	Analyze metrics and create an incident
GET	/api/incidents	Retrieve recorded incidents
POST	/api/incidents/{incident_id}/approve	Approve a pending action and verify its result
Interactive API documentation is available at /docs when the backend is running.
🧪 Testing
Run the automated tests from the project root:
python -m pytest -q
Run an individual test module:
python -m pytest tests/test_detector.py -v
The test suite is intended to cover:
- API request and response behavior.
- Anomaly detector output.
- Workflow diagnosis and action selection.
- Action allowlist enforcement.
- Remediation safety checks.
📈 Evaluation Plan
OpsPilot AI will be evaluated using synthetic and, where available, appropriately collected application metrics.
Metric	Purpose
Precision	Measures how many detected anomalies are genuine
Recall	Measures how many known anomalies are detected
F1-score	Balances precision and recall
False-positive rate	Measures normal events incorrectly flagged
Root-cause accuracy	Measures correct diagnosis against labelled incidents
Remediation success rate	Measures verified successful actions
Mean Time to Resolution (MTTR)	Measures time taken to resolve incidents
Evaluation results will be added after experiments are performed. No performance claims are made until they are measured.
🔐 Security and Safety
OpsPilot AI is a prototype, not a production-ready autonomous operations platform.
- Never execute arbitrary commands generated by an AI model.
- Use a strict allowlist for permitted actions.
- Require server-side approval for state-changing remediation.
- Keep the API restricted to local development until authentication is implemented.
- Do not expose the Docker socket or unrestricted host access.
- Keep credentials and .env files out of Git.
- Record incident decisions and remediation outcomes.
- Add persistent storage, authentication, authorization, and audit logging before production use.
  🛣️ Roadmap
- [] Define project architecture and repository structure.
- [ ] Build the fault-injectable demo service.
- [ ] Configure Prometheus metrics collection.
- [ ] Implement the anomaly detection model.
- [ ] Implement the LangGraph investigation workflow.
- [ ] Add action policies and approval controls.
- [ ] Implement safe remediation and verification.
- [ ] Build the React dashboard.
- [ ] Add persistent incident storage and audit logs.
- [ ] Add evaluation experiments and CI testing.
- [ ] Explore optional LLM-powered root-cause analysis.
## 👥 Team

Developed by a team of **3 members** as a collaborative DevOps and AI/ML project.

### Team Responsibilities

- **Member 1 — Backend & Infrastructure:** Develop the FastAPI backend, Docker configuration, Prometheus monitoring, and database integration.
- **Member 2 — AI/ML & Agent Workflow:** Implement anomaly detection, LangGraph orchestration, incident investigation, and root-cause analysis.
- **Member 3 — Frontend & Safety:** Build the React dashboard, implement remediation policies and approval controls, and integrate the frontend with the backend.

### Collaborative Contributions

All team members will contribute to testing, debugging, documentation, code reviews, and final project integration.

🤝 Contributing
1. Create a feature branch.
2. Make a focused change.
3. Run the relevant tests.
4. Commit with a descriptive message.
5. Open a pull request for review.
Example:
git checkout -b feat/anomaly-detection
git add .
git commit -m "feat: implement anomaly detection"
git push -u origin feat/anomaly-detection
📄 License
Choose a license before distributing or reusing the project. For an open-source academic project, the MIT License is one option. Add a LICENSE file if you choose it.
⭐ Acknowledgements
Built for learning and experimentation in:
- Artificial Intelligence and Machine Learning.
- DevOps and site reliability engineering.
- Application observability.
- Workflow orchestration.
- Safe, human-supervised automation.
OpsPilot AI — Detect problems. Investigate intelligently. Remediate safely.
