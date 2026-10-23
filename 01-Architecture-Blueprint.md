# 🏛️ 01. Architecture Blueprint & System Topology

This document details the multi-tiered architecture, structural boundaries, domain class models, and data flow mechanics of the **Emirates P2P Intelligence Platform**.

---

## 🏗️ 1. Multi-Tier Component Architecture

The platform adopts a decoupled microservice-ready topology with strict separation of concerns across the client presentation layer, the application logic gateway, the predictive machine learning engine, and the immutable persistence layer.

```mermaid
flowchart TD
    subgraph ClientLayer ["Client Presentation Layer (Vercel Edge CDN)"]
        UI["React 19 SPA (TypeScript)"]
        Tailwind["Tailwind CSS v4 Design Tokens"]
        Charts["Recharts 3.10 Visualization Suite"]
        Store["State Management & Session Cache"]
    end

    subgraph APIGateway ["API Service Layer (FastAPI / Uvicorn Port 8000)"]
        Router["FastAPI Application Router (/api/v1)"]
        AuthMiddleware["RBAC & Security Middleware"]
        PydanticGuard["Pydantic v2 DTO Serializer & Guard"]
    end

    subgraph CoreServices ["Core Domain Service Engines"]
        SC["SmartCheck Engine<br/>Deterministic Rules P2P-REQ-001..008"]
        FT["FlowTrack State Engine<br/>Stage Management & SLAs"]
        PL["ProcessLens Service<br/>PM4Py Direct Event Graph Miner"]
        ML["AI Prediction Service<br/>ReturnPredict & DelayPredict"]
        TWM["3-Way Matching Engine<br/>Vector Price & Quantity Match"]
        Audit["Cryptographic Audit Trail Engine"]
    end

    subgraph DataLayer ["Persistence & Telemetry Tier"]
        SQLite[("Relational Store<br/>SQLAlchemy Engine")]
        OrgCatalog[("Organizational Position Directory<br/>(CSV / Master Data)")]
        BPIDataset[("BPI Challenge 2019 Telemetry<br/>6.8M+ Process Event Logs")]
    end

    UI -->|HTTPS / REST API Requests| Router
    Router --> AuthMiddleware
    AuthMiddleware --> PydanticGuard
    PydanticGuard --> SC
    PydanticGuard --> FT
    PydanticGuard --> PL
    PydanticGuard --> ML
    PydanticGuard --> TWM

    SC <--> OrgCatalog
    FT <--> SQLite
    PL <--> BPIDataset
    ML <--> SQLite
    TWM <--> SQLite
    Audit <--> SQLite
```

### Architectural Principles:
1. **Zero-Leakage Submission Cutoff:** The AI prediction services strictly ingest features known at the time of initial submission ($t_0$), avoiding data-leakage from downstream lifecycle outcomes.
2. **Deterministic-First Validation:** No request touches the human review queue unless it has cleanly passed the pre-submission SmartCheck validation matrix.
3. **Stateless Service Layer:** The FastAPI service tier is stateless, enabling horizontal scaling behind an application load balancer.
4. **Append-Only Auditing:** State modifications trigger synchronous hash-chained audit events recording actor identity, timestamps, and correlation IDs.

---

## ⚡ 2. End-to-End Request Submission & Validation Lifecycle

The interaction below illustrates how a Line Manager interacts with the SmartCheck engine and receives instant advisory risk assessments before submission:

```mermaid
sequenceDiagram
    autonumber
    actor Manager as Line Manager
    participant UI as React 19 Frontend
    participant API as FastAPI Gateway
    participant SC as SmartCheck Engine
    participant ML as Prediction Service
    participant DB as Relational Database
    participant Audit as Audit Logger

    Manager->>UI: Enters Request Details (Destination Position, Grade, CC)
    UI->>API: POST /api/v1/rules/validate (Pre-submission Check)
    API->>SC: Run Rules P2P-REQ-001 to P2P-REQ-008
    SC-->>API: ValidationResult (0 Errors, 1 Warning)
    API-->>UI: Return Clean Status & Warnings
    
    Manager->>UI: Clicks "Submit Request"
    UI->>API: POST /api/v1/requests (Payload + Submitter Metadata)
    API->>DB: Persist RequestModel (State = 'Pending_Line_Approval')
    
    par Async Intelligence Tasks
        API->>ML: Compute ReturnPredict_v1 Risk Band
        ML-->>API: Score: 0.12 (Low Risk)
        API->>ML: Compute DelayPredict_v1 SLA Probability
        ML-->>API: Score: 0.18 (Low SLA Risk)
        API->>DB: Store Prediction Records
    and Audit Logging
        API->>Audit: Record "CREATE_REQUEST" with Correlation ID
        Audit->>DB: Commit Append-Only Audit Entry
    end

    API-->>UI: 201 Created (Request ID: REQ-2026-EK882)
    UI-->>Manager: Display Confirmation & Live FlowTrack Timeline
```

---

## 🧩 3. Core Backend Domain Model & Object Relationships

The backend employs SQLAlchemy 2.0 ORM entities with strict relational constraints:

```mermaid
classDiagram
    class RequestModel {
        +String request_id [PK]
        +String request_type
        +String current_state
        +String submitter_role
        +String candidate_id
        +String current_grade
        +String target_grade
        +Integer grade_jump
        +String destination_position_id
        +String department
        +String cost_center
        +Integer is_safety_critical
        +Integer lead_time_days
        +String effective_date
        +Float target_sla_days
        +Float total_elapsed_days
        +String current_owner_role
        +DateTime created_at
        +DateTime updated_at
        +transition_to(new_state)
    }

    class WorkflowEventModel {
        +String event_id [PK]
        +String request_id [FK]
        +String stage
        +String actor_role
        +String team
        +String timestamp
        +Float duration_hours
        +String outcome
        +String reason_code
    }

    class ValidationRunModel {
        +String run_id [PK]
        +String request_id [FK]
        +String rule_version
        +DateTime checked_at
        +Boolean result
        +String findings_json
    }

    class PredictionModel {
        +String prediction_id [PK]
        +String request_id [FK]
        +String target
        +Float score
        +String risk_band
        +String model_version
        +DateTime generated_at
        +String explanation_json
    }

    class AuditEventModel {
        +String audit_id [PK]
        +String actor
        +String action
        +String object_type
        +String object_id [FK]
        +DateTime timestamp
        +String correlation_id
        +String details_json
    }

    RequestModel "1" -- "0..*" WorkflowEventModel : triggers
    RequestModel "1" -- "0..*" ValidationRunModel : evaluated_by
    RequestModel "1" -- "0..*" PredictionModel : assessed_by
    RequestModel "1" -- "0..*" AuditEventModel : audited_by
```

---

## ⚖️ 4. Technology Stack Matrix

The platform's technical choices are benchmarked based on technical implementation complexity versus strategic enterprise impact:

```mermaid
quadrantChart
    title Platform Technology Stack: Complexity vs Enterprise Impact
    x-axis Low Technical Complexity --> High Technical Complexity
    y-axis Low Strategic Impact --> High Strategic Impact
    quadrant-1 Transformational Core
    quadrant-2 High Efficiency Quick-Wins
    quadrant-3 Foundational Utilities
    quadrant-4 Specialized Enhancements
    "React 19 & Tailwind CSS v4": [0.35, 0.88]
    "FastAPI & Pydantic v2": [0.28, 0.82]
    "SmartCheck Deterministic Engine": [0.42, 0.95]
    "PM4Py Process Mining Engine": [0.85, 0.92]
    "Gradient Boosted ReturnPredict": [0.72, 0.86]
    "Random Forest DelayPredict": [0.68, 0.84]
    "SQLAlchemy & SQLite/Postgres": [0.30, 0.70]
    "3-Way Vector Matching Engine": [0.78, 0.89]
    "Vercel Edge Global Deployment": [0.20, 0.75]
```

---

## 🔒 5. Security Architecture & Personas

The platform implements strict Role-Based Access Control (RBAC):

| Persona Role | Permitted Capabilities | Restrictions |
| :--- | :--- | :--- |
| **Line Manager (`manager`)** | Create request, run SmartCheck pre-check, view own department requests, endorse stage transitions. | Cannot approve cross-department transfers or alter global policy rules. |
| **HR Operations (`hr`)** | Review all pending requests, approve/reject/return requests, inspect predictive risk explanations, view team workload queues. | Cannot bypass deterministic rule errors; all decisions require mandatory reason codes. |
| **Executive / Analyst (`analyst`)** | Access ProcessLens mining, benchmark BPI 2019 graphs, evaluate ROI calculator, inspect global SLA trends. | Read-only access to operational queues; cannot modify request states. |
| **Compliance Auditor (`auditor`)** | Query append-only audit trail, verify cryptographic event hashes, inspect rule exception logs. | Read-only access across all organizational units. |
