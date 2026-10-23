# 🚀 08. Deployment, DevOps & Production Runbook

This guide outlines deployment architectures, CI/CD automation pipelines, Git branching strategies, zero-downtime release procedures, and container topologies for the **Emirates P2P Intelligence Platform**.

---

## 🛠️ 1. Continuous Delivery (CI/CD) Pipeline Architecture

The delivery pipeline automates linting, test execution, container building, and zero-downtime deployments to Vercel and container orchestration:

```mermaid
flowchart TD
    subgraph Trigger ["Code Commit & Pull Request"]
        GitPush["Developer Pushes to main / develop"]
        GHActions["GitHub Actions Runner Activated"]
    end

    subgraph QualityGate ["Automated Verification Gates"]
        Lint["Lint & Typecheck<br/>(ESLint, Prettier, Ruff, MyPy)"]
        UnitPy["Backend Unit Tests<br/>(pytest backend/tests -v)"]
        UnitReact["Frontend Unit Tests<br/>(vitest frontend/src)"]
        SecScan["Security & Dependency Audit<br/>(pip-audit & npm audit)"]
    end

    subgraph BuildAndPackage ["Build & Containerization"]
        ViteBuild["Vite Static Production Build<br/>(npm run build --prefix frontend)"]
        DockerBuild["Docker Multi-Stage Container Build<br/>(FastAPI Uvicorn Image)"]
    end

    subgraph Deployment ["Zero-Downtime Global Deployment"]
        VercelCDN["Vercel Global Edge Network<br/>(Instant CDN Invalidation)"]
        ProdCluster["High-Availability API Container Cluster<br/>(Kubernetes / Cloud Run)"]
    end

    GitPush --> GHActions
    GHActions --> Lint
    GHActions --> UnitPy
    GHActions --> UnitReact
    GHActions --> SecScan

    Lint & UnitPy & UnitReact & SecScan --> BuildAndPackage
    BuildAndPackage --> ViteBuild
    BuildAndPackage --> DockerBuild

    ViteBuild --> VercelCDN
    DockerBuild --> ProdCluster
```

---

## 🌿 2. Git Branching & Semantic Release Strategy

The platform maintains strict trunk-based stability with feature branching and automated semantic versioning:

```mermaid
gitGraph
    commit id: "v1.0.0-initial"
    branch develop
    checkout develop
    commit id: "feat-smartcheck-rules"
    commit id: "feat-flowtrack-modal"
    branch feature/ml-models
    checkout feature/ml-models
    commit id: "train-returnpredict"
    commit id: "calibrate-delaypredict"
    checkout develop
    merge feature/ml-models id: "merge-ml-pipeline"
    commit id: "test-coverage-95"
    checkout main
    merge develop id: "v1.1.0-release" tag: "v1.1.0"
    checkout develop
    branch hotfix/cors-patch
    checkout hotfix/cors-patch
    commit id: "fix-allowed-headers"
    checkout main
    merge hotfix/cors-patch id: "v1.1.1-hotfix" tag: "v1.1.1"
    checkout develop
    merge hotfix/cors-patch id: "sync-hotfix"
```

---

## 🏛️ 3. High-Availability Production Kubernetes Topology

For mission-critical Emirates aviation supply chain operations, the backend deploys across multi-zone Kubernetes clusters:

```mermaid
flowchart TD
    User([🌍 Global Emirates Traffic]) --> Cloudflare["Cloudflare Enterprise WAF / DDoS Shield"]
    Cloudflare --> Ingress["NGINX Ingress Controller / ALB"]
    
    subgraph K8sCluster ["Kubernetes Production Cluster (DXB-East Region)"]
        Ingress --> SvcAPI["Kubernetes Service: api-service"]
        
        subgraph PodsZoneA ["Availability Zone A"]
            Pod1["FastAPI Pod A1<br/>(Uvicorn Workers: 4)"]
            Pod2["FastAPI Pod A2<br/>(Uvicorn Workers: 4)"]
        end

        subgraph PodsZoneB ["Availability Zone B"]
            Pod3["FastAPI Pod B1<br/>(Uvicorn Workers: 4)"]
            Pod4["FastAPI Pod B2<br/>(Uvicorn Workers: 4)"]
        end

        SvcAPI --> Pod1 & Pod2 & Pod3 & Pod4
        
        subgraph CachingTier ["In-Memory Caching & Bus"]
            RedisCluster[("Redis Enterprise Cluster<br/>(Session & WS Queue Bus)")]
        end

        subgraph DatabaseTier ["High-Availability Database Cluster"]
            DB_Primary[("PostgreSQL 16 Primary<br/>(Active Write Node)")]
            DB_Replica[("PostgreSQL 16 Read Replica<br/>(Multi-AZ Hot Standby)")]
            DB_Primary -->|Synchronous Streaming Replication| DB_Replica
        end
    end

    Pod1 & Pod2 & Pod3 & Pod4 <--> RedisCluster
    Pod1 & Pod2 & Pod3 & Pod4 -->|Writes & Transactions| DB_Primary
    Pod1 & Pod2 & Pod3 & Pod4 -->|Read Queries & Analytics| DB_Replica
```

---

## 📅 4. Enterprise Rollout Phased Timeline

The platform execution roadmap follows a structured 4-phase rollout methodology:

```mermaid
gantt
    title Emirates P2P Intelligence: Enterprise Implementation Roadmap
    dateFormat  YYYY-MM-DD
    section Phase 1: Proof-of-Concept
    BPI 2019 Dataset Ingestion       :done,    p1_1, 2026-08-01, 2026-08-20
    SmartCheck Rule Prototypes        :done,    p1_2, 2026-08-15, 2026-09-05
    Model Training (ReturnPredict)    :done,    p1_3, 2026-09-01, 2026-09-25
    section Phase 2: Pilot Deployment
    FastAPI & React 19 Integration    :done,    p2_1, 2026-09-20, 2026-10-10
    Engineering Division Pilot Run    :active,  p2_2, 2026-10-05, 2026-10-31
    End-to-End SLA Stress Testing     :         p2_3, 2026-10-25, 2026-11-15
    section Phase 3: Flight Ops Rollout
    Flight Operations Portal Launch   :         p3_1, 2026-11-10, 2026-12-05
    Airside Clearance Auto-Sync       :         p3_2, 2026-11-20, 2026-12-20
    section Phase 4: Enterprise Scale
    SAP ERP Direct Settlement Bridge  :         p4_1, 2026-12-15, 2027-01-25
    Global Group Rollout (All Units)  :         p4_2, 2027-01-10, 2027-02-28
```

---

## 🏃 5. Production Operations Runbook & Health Checks

### Routine Verification Commands:

```bash
# 1. Check API Liveness & Readiness Probes
curl -f http://localhost:8000/docs -I

# 2. Execute Deterministic Validation Test Suite
pytest backend/tests/test_smart_check.py -v

# 3. Verify Database Integrity & Schema Migrations
python -c "from backend.app.core.database import engine; print(engine.connect())"

# 4. Review Machine Learning Calibration & Ingestion Logs
pytest backend/tests/test_api.py -k "test_predictions" -v
```

### Operational Troubleshooting Matrix:

| Symptom | Root Cause | Immediate Action |
| :--- | :--- | :--- |
| **HTTP 502 Bad Gateway on Frontend** | FastAPI service crashed or port 8000 unreachable. | Check `docker logs` or systemd service; restart Uvicorn process. |
| **P2P-REQ-001 False Failures** | `org_positions.csv` missing from configured `DATA_PATH`. | Verify mount path in `.env` (`DATA_PATH=/data/org_positions.csv`). |
| **High WebSocket Disconnect Rate** | NGINX proxy closing idle keep-alive connections. | Set `proxy_read_timeout 3600s;` in NGINX ingress configuration. |
| **Prediction Inference Lag (&gt; 50ms)** | SQLite disk I/O contention during bulk testing. | Migrate connection pool to PostgreSQL or enable SQLite WAL mode (`PRAGMA journal_mode=WAL;`). |
