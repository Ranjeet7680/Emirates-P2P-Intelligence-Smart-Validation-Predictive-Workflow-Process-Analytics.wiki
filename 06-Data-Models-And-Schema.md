# 🗄️ 06. Data Models, Schema & Entity-Relationship Architecture

This chapter provides the relational database schema, entity-relationship diagrams, Pydantic Data Transfer Objects (DTO) specifications, and cryptographic audit log structure.

---

## 🗃️ 1. Relational Entity-Relationship Diagram (ERD)

The data model is implemented via SQLAlchemy 2.0 ORM with primary keys, indexes, and foreign key relations:

```mermaid
erDiagram
    REQUESTS ||--o{ WORKFLOW_EVENTS : "triggers"
    REQUESTS ||--o{ VALIDATION_RUNS : "evaluated_by"
    REQUESTS ||--o{ PREDICTIONS : "scored_by"
    REQUESTS ||--o{ AUDIT_EVENTS : "audited_by"
    POSITIONS ||--o{ REQUESTS : "targets"

    REQUESTS {
        string request_id PK "Unique Request Identifier (e.g. REQ-2026-EK101)"
        string request_type "Transfer, Promotion, Assignment, Grade Step"
        string current_state "Draft, Pending_Line_Approval, Pending_HR_Review, etc."
        string submitter_role "Line Manager, Department Head"
        string candidate_id "Employee ID (e.g. EK-9921)"
        string current_grade "Current Pay Grade (e.g. EK-06)"
        string target_grade "Destination Grade (e.g. EK-07)"
        int grade_jump "Calculated Grade Differential"
        string destination_position_id FK "Position Master ID"
        string department "Department / Operating Division"
        string cost_center "Cost Center Accounting Code"
        int is_safety_critical "Flag for Aviation Airside / GCAA Scope"
        int lead_time_days "Advance Lead Time (Target >= 14)"
        string effective_date "Scheduled Implementation Date"
        float target_sla_days "Configured Target SLA (Default: 5.0)"
        float total_elapsed_days "Total Time in Flight"
        string current_owner_role "Role currently possessing task"
        datetime created_at "Timestamp of Creation"
        datetime updated_at "Timestamp of Last Mutation"
    }

    WORKFLOW_EVENTS {
        string event_id PK "Unique Workflow Step ID"
        string request_id FK "Associated Request Reference"
        string stage "Current Workflow Stage Name"
        string actor_role "Actor Role Executing Action"
        string team "Operational Unit / Team"
        string timestamp "ISO 8601 Timestamp of Transition"
        float duration_hours "Stage Processing Duration"
        string outcome "Endorsed, Returned, Approved, Rejected"
        string reason_code "Structured Reason Tag"
    }

    VALIDATION_RUNS {
        string run_id PK "Unique Validation Run ID"
        string request_id FK "Request Reference"
        string rule_version "Active SmartCheck Catalog Version"
        datetime checked_at "Validation Timestamp"
        boolean result "True if 0 blocking errors"
        text findings_json "Serialized Rule Findings Array"
    }

    PREDICTIONS {
        string prediction_id PK "Unique Inference Identifier"
        string request_id FK "Request Reference"
        string target "ReturnPredict or DelayPredict"
        float score "Calibrated Probability Score [0.0..1.0]"
        string risk_band "Low, Medium, High"
        string model_version "Trained Model Artifact Version"
        datetime generated_at "Prediction Timestamp"
        text explanation_json "SHAP / Tree Feature Attributions"
    }

    AUDIT_EVENTS {
        string audit_id PK "Unique Audit Log Entry ID"
        string actor "Authenticated User / System Daemon"
        string action "CREATE_REQUEST, TRANSITION_STATE, etc."
        string object_type "Request, Position, RuleCatalog"
        string object_id FK "Target Object ID"
        datetime timestamp "Synchronous Server Timestamp"
        string correlation_id "Tracing Correlation UUID"
        text details_json "Cryptographic Hash & Changed Fields"
    }

    POSITIONS {
        string position_id PK "Unique Position Identifier"
        string job_title "Standard Aviation Role Title"
        string department "Department / Operating Group"
        string cost_center "Authorized Cost Center Ledger"
        string current_grade "Grade Band for Position"
        float fte_capacity "Authorized Full-Time Equivalent"
        float current_fte_filled "Active Assigned FTE Count"
        boolean is_safety_critical "GCAA / AVSEC Mandate"
        boolean active_flag "Active or Inactive / Frozen"
    }
```

---

## 🏛️ 2. Pydantic Data Transfer Objects (DTO) Contract Hierarchy

API endpoints accept and return strictly typed Pydantic v2 schemas:

```mermaid
classDiagram
    class RequestBase {
        +str request_type
        +str candidate_id
        +str current_grade
        +str target_grade
        +str destination_position_id
        +str department
        +str cost_center
        +str effective_date
        +str justification
    }

    class RequestCreate {
        +str submitter_role
        +str clearance_reference
        +str reporting_position_id
    }

    class RequestResponse {
        +str request_id
        +str current_state
        +int grade_jump
        +int is_safety_critical
        +int lead_time_days
        +float total_elapsed_days
        +str current_owner_role
        +datetime created_at
        +datetime updated_at
    }

    class ValidationFinding {
        +str rule_id
        +str severity
        +str field_name
        +str message
        +str correction_hint
        +str evidence
    }

    class ValidationResult {
        +bool valid
        +bool has_blocking_errors
        +int error_count
        +int warning_count
        +List~ValidationFinding~ findings
        +str checked_at
    }

    class PredictionDetail {
        +str target
        +float score
        +str risk_band
        +str model_version
        +Dict~str, float~ top_factors
    }

    RequestBase <|-- RequestCreate
    RequestBase <|-- RequestResponse
    ValidationResult *-- ValidationFinding
    RequestResponse ..> ValidationResult : validated_by
    RequestResponse ..> PredictionDetail : accompanied_by
```

---

## 🔒 3. Immutable Cryptographic Audit Log Hashing Chain

To satisfy UAE Federal Data Protection Law and aviation security oversight, every state transition is sealed in an append-only cryptographic hash chain:

```mermaid
flowchart TD
    subgraph EventN_Minus_1 ["Audit Event Block N-1"]
        ID1["audit_id: AUD-10882"]
        Act1["action: TRANSITION_STAGE (Line Endorsement)"]
        Hash1["block_hash: 7f83b1657ff1..."]
    end

    subgraph EventN ["New Audit Event Block N"]
        ID2["audit_id: AUD-10883"]
        Act2["action: TRANSITION_STAGE (HR Clearance)"]
        Prev["prev_hash: 7f83b1657ff1..."]
        Payload["payload: {request_id: REQ-101, actor: HR-442}"]
        Time["timestamp: 2026-10-23T14:32:00Z"]
        HashCalc["SHA-256 (prev_hash + payload + timestamp)"]
        Hash2["new_hash: e3b0c44298fc..."]
    end

    subgraph Verification ["Continuous Tamper Verification"]
        Verifier["Periodic Blockchain-Style Verification Daemon"]
        Verifier -->|Scan Hash Chain| CheckChain{"Does Hash_N match<br/>recalculated SHA-256?"}
        CheckChain -->|Valid| Green["🟢 Audit Chain Sealed & Intact"]
        CheckChain -->|Mismatch| Red["🚨 TAMPER ALERT: Unauthorized DB Mutation Detected"]
    end

    Hash1 --> Prev
    Prev --> HashCalc
    Payload --> HashCalc
    Time --> HashCalc
    HashCalc --> Hash2
    Hash2 --> Verifier
```

---

## 🔄 4. Entity State Machine Life History

The table and state diagram illustrate all permissible entity state transitions:

```mermaid
stateDiagram-v2
    [*] --> Draft : Line Manager Creates Form
    Draft --> Pending_Line_Approval : Submit (0 SmartCheck Errors)
    
    Pending_Line_Approval --> Pending_Dept_Head : Line Approves (Within Dept)
    Pending_Line_Approval --> Pending_Releasing_Head : Line Approves (Inter-Dept Transfer)
    Pending_Line_Approval --> Returned_For_Correction : Line Disapproves Prerequisite
    
    Pending_Releasing_Head --> Pending_Dept_Head : Releasing Head Authorizes Release
    Pending_Releasing_Head --> Rejected_Closed : Releasing Head Denies Release

    Pending_Dept_Head --> Pending_HR_Review : Dept Head Endorses Budget & Role
    Pending_Dept_Head --> Returned_For_Correction : Dept Head Requests Edits

    Pending_HR_Review --> Ready_For_ERP_Sync : Central HR Confirms Compliance
    Pending_HR_Review --> Returned_For_Correction : Missing Security Stamp
    Pending_HR_Review --> Rejected_Closed : Policy Non-Compliance

    Returned_For_Correction --> Pending_Line_Approval : Submitter Resolves Findings

    Ready_For_ERP_Sync --> Completed : Automated Roster Integration
    Completed --> [*]
    Rejected_Closed --> [*]
```
