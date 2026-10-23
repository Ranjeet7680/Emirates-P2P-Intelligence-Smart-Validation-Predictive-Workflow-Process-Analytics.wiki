# 👥 03. Smart Position-to-Person Routing & Hierarchy Engine

This section details the organizational graph algorithms, approval routing mechanics, peer-queue load balancing, and deterministic validation rules that govern the **Smart Position-to-Person (P2P)** engine.

---

## 🌳 1. Position-to-Person Graph Traversal & Authority Resolver

In aviation operations spanning flight operations, line engineering, in-flight catering, and airport services, static hierarchy lookup tables cause approval deadlocks. The dynamic graph resolver traverses organizational reporting relationships, spending limits, and departmental delegations:

```mermaid
flowchart TD
    Req([📝 Incoming P2P Request]) --> Parse["Extract Target Position & Department Code"]
    Parse --> LookupPos[("🏢 Query Position Catalog<br/>org_positions.csv")]
    
    LookupPos --> CheckSafety{"Is Position Safety-Critical?<br/>(Flight Ops, MRO, Ramp)?"}
    CheckSafety -->|Yes| EnforceGCAA["Lock Airside Clearance Requirement<br/>Verify GCAA / AVSEC Stamp"]
    CheckSafety -->|No| CheckCrossDept{"Is Inter-Departmental<br/>Transfer?"}
    
    EnforceGCAA --> CheckCrossDept
    
    CheckCrossDept -->|Yes| DualSignoff["Inject Dual Approval Requirement:<br/>1. Originating Dept Head<br/>2. Destination Dept Head"]
    CheckCrossDept -->|No| SingleSignoff["Single Department Head Approval"]

    DualSignoff --> DelegateResolver["Delegation & Proxy Engine<br/>Check Out-of-Office & Queue Backlog"]
    SingleSignoff --> DelegateResolver

    DelegateResolver --> PeerBalance{"Approver Queue > 15 Tasks<br/>or On Flight Duty?"}
    PeerBalance -->|Yes| Reroute["Re-route to Peer Approver with<br/>Equal Financial Delegation Authority"]
    PeerBalance -->|No| DirectAssign["Assign Directly to Designated Primary Approver"]

    Reroute --> Notify["Send Notification & Set SLA Clock (24h)"]
    DirectAssign --> Notify
```

---

## 🔁 2. Multi-Hop Approval Routing & Peer Load Re-Balancing

When managers are deployed on long-haul flight operations or roster rotations, approval queues stall. The platform uses proactive SLA timers and peer delegation:

```mermaid
sequenceDiagram
    autonumber
    participant LineMgr as Requisitioner
    participant Router as Routing Engine
    participant Primary as Primary Approver (Capt. Ahmed)
    participant Peer as Peer Approver (Capt. Sarah)
    participant Queue as HR Operations Queue

    LineMgr->>Router: Submit Transfer Request (ID: REQ-9912)
    Router->>Router: Evaluate Delegation Matrix & Active Duty Roster
    Note over Router,Primary: Capt. Ahmed is currently on long-haul DXB-LHR rotation
    Router->>Primary: Soft Ping via Mobile / Worklist
    
    alt Primary acknowledges within 4 hours
        Primary->>Router: Endorse Request
    else Escalation threshold breached (4 hours elapsed)
        Router->>Router: Check Peer Authority Band for In-flight Service
        Router->>Peer: Rebalance: Route Request to Capt. Sarah (Queue load: 2 items)
        Peer->>Router: Reviews Evidence & Endorses (Approved)
    end

    Router->>Queue: Advance to Central HR Operations Final Review
    Queue-->>LineMgr: Notify: Endorsed by Delegated Authority (Capt. Sarah)
```

---

## ⚡ 3. SmartCheck Rules Execution Pipeline (P2P-REQ-001 to 008)

Every submission passes through a deterministic rule catalog before reaching human worklists:

```mermaid
flowchart TD
    Input["Candidate Submission Payload"] --> R001{"P2P-REQ-001<br/>Target Position Active & Exists?"}
    
    R001 -->|Fail| E001["❌ Error: Position Frozen or Invalid"]
    R001 -->|Pass| R002{"P2P-REQ-002<br/>FTE Capacity Vacancy Available?"}
    
    R002 -->|Fail| E002["❌ Error: Zero Vacant FTE Allocation"]
    R002 -->|Pass| R003{"P2P-REQ-003<br/>Grade Progression Jump <= +1?"}
    
    R003 -->|Fail| E003["❌ Error: Grade Jump Exceeds Policy Limit"]
    R003 -->|Pass| R004{"P2P-REQ-004<br/>Cost Center Matches Department Ledger?"}
    
    R004 -->|Fail| E004["❌ Error: Department / Cost Center Mismatch"]
    R004 -->|Pass| R005{"P2P-REQ-005<br/>Effective Date >= 14 Days Lead?"}
    
    R005 -->|Fail| W005["⚠️ Warning: Short Lead Time Notice"]
    R005 -->|Pass| R006{"P2P-REQ-006<br/>Safety-Critical Position has Airside Clearance?"}
    
    W005 --> R006
    
    R006 -->|Fail| E006["❌ Error: Missing GCAA / AVSEC Clearance"]
    R006 -->|Pass| R007{"P2P-REQ-007<br/>Cross-Department Release Endorsement Attached?"}
    
    R007 -->|Fail| W007["⚠️ Warning: Releasing Head Sign-off Needed"]
    R007 -->|Pass| R008{"P2P-REQ-008<br/>Circular Reporting Line Detected?"}
    
    W007 --> R008
    
    R008 -->|Fail| E008["❌ Error: Position Cannot Report to Itself"]
    R008 -->|Pass| Clean["✅ 0 Errors: Clean Submission Approved for Routing"]
```

### Complete Deterministic Rule Catalog

| Rule ID | Rule Title | Severity | Validation Logic | Correction Guidance |
| :--- | :--- | :--- | :--- | :--- |
| **`P2P-REQ-001`** | Position Existence & Active Status | **Error** | Checks whether `destination_position_id` exists in master catalog and `active_flag == True`. | Select an active, non-frozen organizational position ID. |
| **`P2P-REQ-002`** | FTE Vacancy & Capacity Check | **Error** | Checks `current_fte_filled < fte_capacity`. | Select an unallocated vacant position or request vacancy creation. |
| **`P2P-REQ-003`** | Grade Jump Policy | **Error** | $\Delta Grade = Target - Current \le +1$. | Reduce target grade to allowable +1 step or attach Executive VP waiver. |
| **`P2P-REQ-004`** | Department Cost Center Sync | **Error** | Checks whether entered `cost_center` matches destination position's financial ledger. | Choose the authorized cost center code registered to the department. |
| **`P2P-REQ-005`** | Advance Lead-Time Target | **Warning** | Checks if $T_{eff} - T_{today} \ge 14\text{ calendar days}$. | Select effective date aligned with minimum 14-day payroll cutoffs. |
| **`P2P-REQ-006`** | Airside & Safety Clearance | **Error** | Mandatory security/medical clearance reference for safety-critical roles. | Enter confirmed GCAA medical certificate or AVSEC clearance ID. |
| **`P2P-REQ-007`** | Inter-Department Endorsement | **Warning** | Flagged when applicant moves across distinct division codes. | Ensure releasing department manager provides formal release memo. |
| **`P2P-REQ-008`** | Anti-Circular Reporting Guard | **Error** | Checks whether `reporting_position_id == destination_position_id`. | Specify an independent supervisory position ID for reporting line hierarchy. |

---

## 🔀 4. Inter-Departmental Transfer State Transition Machine

Cross-departmental transfers undergo synchronized dual-department clearances:

```mermaid
stateDiagram-v2
    [*] --> Request_Initiated : Line Manager creates Transfer
    Request_Initiated --> Origin_Dept_Review : Routed to Releasing Department
    
    Origin_Dept_Review --> Destination_Dept_Review : Origin Dept Head Endorses Release
    Origin_Dept_Review --> Transfer_Denied : Origin Dept Rejects (Operational Retention)
    
    Destination_Dept_Review --> Central_HR_Verification : Destination Dept Head Accepts
    Destination_Dept_Review --> Transfer_Denied : Destination Dept Rejects Fit
    
    Central_HR_Verification --> Ready_For_Payroll_Roster : Validated & Cleared
    Central_HR_Verification --> Returned_For_Documentation : Missing Airside ID / Waiver
    
    Returned_For_Documentation --> Destination_Dept_Review : Remediation Provided
    
    Ready_For_Payroll_Roster --> Completed : Effective Date Reached
    Transfer_Denied --> [*]
    Completed --> [*]
```
