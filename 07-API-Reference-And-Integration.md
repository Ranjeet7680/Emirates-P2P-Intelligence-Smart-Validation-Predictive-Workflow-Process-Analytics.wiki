# 🔌 07. RESTful API Reference & System Integration

This reference manual documents the platform's RESTful API endpoints, request/response contracts, authentication middleware, error codes, and real-time event streaming protocols.

---

## 🔐 1. Client-to-API REST Handshake & Middleware Pipeline

All inbound HTTP requests traverse security, rate-limiting, and validation layers before hitting service handlers:

```mermaid
sequenceDiagram
    autonumber
    participant Client as React 19 Client
    participant CORS as CORS & Security Headers
    participant Auth as JWT / OAuth2 Guard
    participant Val as Pydantic Validation Middleware
    participant Route as Endpoint Handler (/api/v1/...)
    participant Audit as Audit Middleware

    Client->>CORS: HTTPS Request + Authorization: Bearer <JWT>
    CORS->>CORS: Check Allowed Origins & Methods
    CORS->>Auth: Forward Validated Request
    
    Auth->>Auth: Verify Token Signature, Expiry, & Role Scope
    alt Invalid or Expired Token
        Auth-->>Client: 401 Unauthorized (Token Expired)
    else Insufficient Role Permissions
        Auth-->>Client: 403 Forbidden (Requires 'HR Operations' Role)
    end

    Auth->>Val: Token Valid (User: Sarah Al-Maktoum, Role: hr)
    Val->>Val: Deserialize & Validate JSON against Pydantic Schema
    alt Schema Validation Fails
        Val-->>Client: 422 Unprocessable Entity (Field Missing)
    end

    Val->>Route: Clean DTO Delivered to Handler
    Route->>Audit: Capture Inbound Request Correlation ID
    Route-->>Client: 200 OK / 201 Created + JSON Response Payload
```

---

## 🗺️ 2. API Routing Mesh & Service Dispatch Layer

The FastAPI backend exposes modular API routers under the `/api/v1` namespace:

```mermaid
flowchart TD
    Root["FastAPI App Instance (main.py)"] --> V1["/api/v1 Router"]
    
    V1 --> R_Req["/requests<br/>Create, List, Detail, Transition, Delete"]
    V1 --> R_Rules["/rules<br/>Validate Payload (P2P-REQ-001..008)"]
    V1 --> R_Pred["/predictions<br/>Infer Return Risk & Delay Probability"]
    V1 --> R_Analytics["/analytics<br/>Metrics, Funnel, Rework Rates, Lead Times"]
    V1 --> R_BPI["/bpi<br/>BPI 2019 Process Mining DFG Graph"]
    V1 --> R_Pos["/positions<br/>Org Directory, FTE Capacity, Vacancies"]
    V1 --> R_Rec["/recommendations<br/>AI Optimization & Intervention Cards"]
    V1 --> R_Audit["/audit<br/>Append-Only Immutable Event Logs"]
    V1 --> R_Export["/export<br/>CSV / JSON Compliance Export"]

    R_Req --> S_WF["Workflow Service & State Machine"]
    R_Rules --> S_SC["SmartCheck Validation Engine"]
    R_Pred --> S_ML["Scikit-Learn ML Service"]
    R_Analytics --> S_An["Analytics Aggregator"]
    R_BPI --> S_BPI["PM4Py Graph Mining Engine"]
```

---

## 📡 3. Real-Time WebSocket & Server-Sent Events (SSE) Push Architecture

To update Line Manager and HR Specialist worklists without manual browser refreshes, the platform supports real-time event notifications:

```mermaid
sequenceDiagram
    autonumber
    participant HR1 as HR Specialist Browser (Dubai HQ)
    participant HR2 as HR Specialist Browser (Heathrow)
    participant Server as FastAPI WebSocket Server
    participant Channel as Redis / In-Memory Broadcast Bus

    HR1->>Server: Connect WS /api/v1/ws/queue-notifications
    HR2->>Server: Connect WS /api/v1/ws/queue-notifications
    Server-->>HR1: 101 Switching Protocols (Connection Open)
    Server-->>HR2: 101 Switching Protocols (Connection Open)

    Note over Server: Line Manager submits REQ-8821 in Flight Deck portal
    Server->>Channel: Publish Event: 'NEW_REQUEST_PENDING_HR'
    
    par Real-Time Broadcast
        Channel->>HR1: Push Notification: "New Safety-Critical Transfer in Flight Ops"
        Channel->>HR2: Push Notification: "New Safety-Critical Transfer in Flight Ops"
    end

    HR1->>HR1: React UI updates badge counter from 4 to 5 instantaneously
```

---

## 🚦 4. API Error Handling & HTTP Status Code Decision Flow

The platform handles operational exceptions with standardized RFC 7807 problem details:

```mermaid
flowchart TD
    Req["Inbound API Call"] --> ExistsCheck{"Resource Exists<br/>in Database?"}
    
    ExistsCheck -->|No| E404["404 Not Found<br/>'Request ID not found'"]
    ExistsCheck -->|Yes| AuthCheck{"User Has Sufficient<br/>Role Authority?"}
    
    AuthCheck -->|No| E403["403 Forbidden<br/>'Insufficient Role Rights'"]
    AuthCheck -->|Yes| RuleCheck{"Valid SmartCheck Payload<br/>(Zero Blocking Errors)?"}
    
    RuleCheck -->|Has Errors| E400["400 Bad Request / 422 Unprocessable<br/>Return Validation Findings Array"]
    RuleCheck -->|Valid| TransCheck{"State Transition Permitted<br/>in Lifecycle Machine?"}
    
    TransCheck -->|Invalid State Hop| E409["409 Conflict<br/>'Cannot transition Draft directly to Approved'"]
    TransCheck -->|Valid| S200["200 OK / 201 Created<br/>Operation Executed Successfully"]
```

---

## 📋 5. Core API Endpoints Summary

| HTTP Verb | Path | Role Scope | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/requests` | All Roles | Fetch paginated list of requests with search and state filters. |
| `POST` | `/api/v1/requests` | `manager`, `hr` | Create and initiate a new P2P request. |
| `GET` | `/api/v1/requests/{id}` | All Roles | Fetch full request details, historical audit events, and ML scores. |
| `POST` | `/api/v1/requests/{id}/transition` | `manager`, `hr` | Advance request lifecycle stage (`Endorse`, `Return`, `Approve`, `Reject`). |
| `POST` | `/api/v1/rules/validate` | All Roles | Execute deterministic SmartCheck engine without committing to database. |
| `POST` | `/api/v1/predictions/predict` | All Roles | Run real-time ReturnPredict and DelayPredict inference on request vector. |
| `GET` | `/api/v1/analytics/kpis` | `hr`, `analyst` | Retrieve aggregate metrics (FTR rate, average cycle time, rework count). |
| `GET` | `/api/v1/bpi/graph` | `hr`, `analyst` | Retrieve PM4Py Directly-Follows Graph nodes and weighted transition edges. |
| `GET` | `/api/v1/audit/logs` | `auditor` | Fetch tamper-evident cryptographic audit logs with hash chain verification. |
| `GET` | `/api/v1/export/csv` | `auditor`, `hr` | Export filtered case records in standardized CSV format for external compliance. |
