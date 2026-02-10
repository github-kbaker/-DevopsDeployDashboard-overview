# DeployDash - Deploy/Release Dashboard

<div align="center">

![DeployDash](https://img.shields.io/badge/DeployDash-CD%20Pipeline%20Monitor-22C55E?style=for-the-badge&logo=github-actions&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

**A production-grade DevOps dashboard for visualizing GitHub Actions CD pipelines and environment promotion flows (dev → stage → prod)**

[Features](#-features) • [Quick Start](#-quick-start) • [API Reference](#-api-reference) • [Architecture](#-architecture) • [Configuration](#%EF%B8%8F-configuration)

</div>

---

## 📸 Screenshots

### Dashboard Overview
- Release selector with version/SHA display
- Environment promotion stepper (DEV → STAGE → PROD)
- DORA metrics (Deploy Frequency, Failure Rate, MTTR)
- Release history table with status badges

### Environment Promotion Rail
```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│     DEV     │────▶│    STAGE    │────▶│    PROD     │
│   ✅ Success │     │  ⏳ Running  │     │  ⏸️ Queued   │
│   1m 45s    │     │   Pending   │     │   Waiting   │
└─────────────┘     └─────────────┘     └─────────────┘
```

---

## ✨ Features

### Core Dashboard
- **Release Management** - Track versions, commits, and branches
- **Environment Promotion** - Visual stepper showing dev → stage → prod flow
- **Status Tracking** - Real-time status badges (success, failed, running, queued, waiting_approval)
- **DORA Metrics** - Deploy Frequency, Failure Rate, Mean Time To Recovery

### Release Details
- **Per-Environment Cards** - Started/finished times, duration, actor, approver
- **Rollback Functionality** - One-click rollback to previous releases
- **PR Tracking** - View PRs included in each release
- **Change Summaries** - Quick overview of what's in each release
- **Logs Links** - Direct links to GitHub Actions run logs

### Settings & Configuration
- **Repository Management** - Add/remove repositories to track
- **Multi-Repo Support** - Configure multiple GitHub repositories
- **Mock Data Generation** - Demo mode with realistic test data

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ and Yarn
- Python 3.9+
- MongoDB 6.0+

### Installation

```bash
# Clone the repository
git clone https://github.com/github-kbaker/DevopsDeployDashboard.git
cd DevopsDeployDashboard

# Backend setup
cd backend
pip install -r requirements.txt
cp .env.example .env
# Edit .env with your MongoDB connection string

# Frontend setup
cd ../frontend
yarn install
cp .env.example .env
# Edit .env with your backend URL

# Start services
# Terminal 1 - Backend
cd backend
uvicorn server:app --host 0.0.0.0 --port 8001 --reload

# Terminal 2 - Frontend
cd frontend
yarn start
```

### Environment Variables

#### Backend (`/backend/.env`)
```env
MONGO_URL="mongodb://localhost:27017"
DB_NAME="deploy_dashboard"
CORS_ORIGINS="*"
# GITHUB_TOKEN="ghp_xxxx"  # Optional: For live GitHub API integration
```

#### Frontend (`/frontend/.env`)
```env
REACT_APP_BACKEND_URL=http://localhost:8001
```

---

## 📡 API Reference

### Releases

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/releases` | List all releases (sorted by date) |
| `GET` | `/api/releases/{id}` | Get release details |
| `POST` | `/api/releases` | Create a new release |
| `POST` | `/api/releases/{id}/promote?to={env}` | Promote release to stage/prod |
| `POST` | `/api/releases/{id}/rollback?env={env}` | Rollback release in environment |
| `POST` | `/api/releases/regenerate` | Regenerate mock data |

### Repositories

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/repos` | List configured repositories |
| `POST` | `/api/repos` | Add a repository |
| `DELETE` | `/api/repos/{id}` | Remove a repository |

### Metrics

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/metrics` | Get DORA metrics |

### Example Requests

```bash
# Get all releases
curl -X GET "http://localhost:8001/api/releases"

# Get specific release
curl -X GET "http://localhost:8001/api/releases/{release_id}"

# Promote to stage
curl -X POST "http://localhost:8001/api/releases/{release_id}/promote?to=stage"

# Rollback prod
curl -X POST "http://localhost:8001/api/releases/{release_id}/rollback?env=prod"

# Add repository
curl -X POST "http://localhost:8001/api/repos" \
  -H "Content-Type: application/json" \
  -d '{"owner": "facebook", "repo": "react", "default_branch": "main"}'

# Get metrics
curl -X GET "http://localhost:8001/api/metrics"
```

### Response Examples

#### Release Object
```json
{
  "id": "uuid",
  "release_id": "release-15",
  "version": "v1.15.0",
  "commit_sha": "7e4266b",
  "branch": "main",
  "repo": "org/deploy-demo",
  "created_at": "2025-01-17T21:53:00Z",
  "dev": {
    "status": "success",
    "started_at": "2025-01-17T21:53:00Z",
    "finished_at": "2025-01-17T21:55:00Z",
    "duration_seconds": 120,
    "actor": "alice",
    "approver": null,
    "logs_url": "https://github.com/org/repo/actions/runs/123456"
  },
  "stage": {
    "status": "running",
    "started_at": "2025-01-17T22:00:00Z",
    "actor": "bob",
    "approver": "release-manager"
  },
  "prod": {
    "status": "queued"
  },
  "prs_included": ["#123: Fix auth bug", "#124: Add new feature"],
  "change_summary": "Release v1.15.0 includes bug fixes and improvements"
}
```

#### Metrics Object
```json
{
  "deployment_frequency": 0.5,
  "failure_rate": 6.67,
  "mttr_minutes": 27.01,
  "total_deployments": 15,
  "successful_deployments": 14,
  "failed_deployments": 1
}
```

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend (React)                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │  Dashboard  │  │  Settings   │  │    Release Detail       │  │
│  │  - Stepper  │  │  - Repos    │  │    - Env Cards          │  │
│  │  - Metrics  │  │  - Config   │  │    - Rollback           │  │
│  │  - Table    │  │             │  │    - PRs                │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
└─────────────────────────────┬───────────────────────────────────┘
                              │ HTTP/REST
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                       Backend (FastAPI)                         │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                      /api Routes                        │    │
│  │  /releases  /releases/{id}  /repos  /metrics            │    │
│  │  /releases/{id}/promote  /releases/{id}/rollback        │    │
│  └─────────────────────────────────────────────────────────┘    │
│                              │                                  │
│  ┌───────────────┐  ┌────────┴────────┐  ┌─────────────────┐   │
│  │ Mock Data Gen │  │  Business Logic  │  │  GitHub API     │   │
│  │ (Demo Mode)   │  │  (Promotions)    │  │  (Future)       │   │
│  └───────────────┘  └─────────────────┘  └─────────────────┘   │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        MongoDB                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │  releases   │  │ repo_configs│  │     (future tables)     │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19, TailwindCSS, Shadcn/UI, Lucide Icons |
| Backend | FastAPI, Pydantic, Motor (async MongoDB) |
| Database | MongoDB |
| Styling | "Void Terminal" dark theme, JetBrains Mono font |

---

## ⚙️ Configuration

### GitHub Actions Workflow (Recommended Structure)

For full integration, structure your GitHub Actions workflow like this:

```yaml
# .github/workflows/deploy.yml
name: Deploy Pipeline

on:
  push:
    tags:
      - 'v*'

jobs:
  deploy_dev:
    runs-on: ubuntu-latest
    environment: dev
    steps:
      - name: Deploy to Dev
        run: echo "Deploying to dev..."

  deploy_stage:
    needs: deploy_dev
    runs-on: ubuntu-latest
    environment: stage  # Requires approval
    steps:
      - name: Deploy to Stage
        run: echo "Deploying to stage..."

  deploy_prod:
    needs: deploy_stage
    runs-on: ubuntu-latest
    environment: prod  # Requires approval
    steps:
      - name: Deploy to Prod
        run: echo "Deploying to prod..."
```

### GitHub Environments Setup

Configure GitHub Environments for approval gates:

| Environment | Protection Rules |
|-------------|-----------------|
| `dev` | No approval required |
| `stage` | Optional approval |
| `prod` | Required approval, restricted reviewers |

---

## 📁 Project Structure

```
├── backend/
│   ├── server.py           # FastAPI application
│   ├── requirements.txt    # Python dependencies
│   └── .env               # Environment variables
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx      # Main dashboard
│   │   │   ├── Settings.jsx       # Repo configuration
│   │   │   └── ReleaseDetail.jsx  # Release details
│   │   ├── components/
│   │   │   ├── Header.jsx         # Navigation header
│   │   │   ├── EnvStepper.jsx     # Environment promotion stepper
│   │   │   └── ReleaseTable.jsx   # Release history table
│   │   ├── App.js
│   │   ├── App.css
│   │   └── index.css
│   ├── package.json
│   └── .env
│
└── README.md
```

---

## 🎨 Design System

### Theme: "Void Terminal"
- **Background**: `#050505` (near black)
- **Cards**: `#0A0A0A` with `#262626` borders
- **Typography**: JetBrains Mono (monospace), Inter (body)

### Status Colors
| Status | Color | Hex |
|--------|-------|-----|
| Success | Green | `#22C55E` |
| Failed | Red | `#EF4444` |
| Running | Purple | `#A855F7` |
| Waiting Approval | Amber | `#F59E0B` |
| Queued | Gray | `#71717A` |

---

## 🔮 Roadmap

### Phase 1 (Current) ✅
- [x] Dashboard with release list
- [x] Environment promotion stepper
- [x] DORA metrics display
- [x] Release history table
- [x] Settings page for repo config
- [x] Rollback functionality
- [x] Mock data generation

### Phase 2 (Planned)
- [ ] GitHub API integration (live data)
- [ ] Webhook receiver for real-time updates
- [ ] User authentication/RBAC
- [ ] Slack/Discord notifications

### Phase 3 (Future)
- [ ] Advanced analytics with charts
- [ ] Audit log viewer
- [ ] Deployment scheduling
- [ ] Custom approval workflows
- [ ] Multi-tenant support

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- [Shadcn/UI](https://ui.shadcn.com/) - UI Components
- [Lucide](https://lucide.dev/) - Icons
- [FastAPI](https://fastapi.tiangolo.com/) - Backend Framework
- [TailwindCSS](https://tailwindcss.com/) - Styling

---

<div align="center">

**Built with ❤️ for DevOps teams**

[Report Bug](https://github.com/github-kbaker/DevopsDeployDashboard/issues) • [Request Feature](https://github.com/github-kbaker/DevopsDeployDashboard/issues)

</div>
