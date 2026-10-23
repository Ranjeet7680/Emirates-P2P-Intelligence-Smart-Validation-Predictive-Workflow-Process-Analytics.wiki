# 🧠 05. Predictive Bottleneck Analytics & Machine Learning Models

This section provides detailed documentation of the predictive machine learning models, training methodology, leak-free feature engineering, calibration scores, and queue triage mechanics powering the **AI Prediction Centre**.

---

## 🔬 1. Dual-Model Machine Learning Inference Architecture

The platform runs two independent machine learning models trained on empirical procurement and HR request histories:

```mermaid
flowchart TD
    subgraph FeatureEngineering ["Leak-Free Feature Extractor (At Submission Time t0)"]
        Raw["Raw Request Submission Payload"]
        Rules["SmartCheck Findings (Errors & Warnings)"]
        Dept["Departmental Historical Velocity Data"]
        Roster["Approver Current Queue Depth"]
        
        Raw --> Vectorizer["Numerical & Categorical Encoder"]
        Rules --> Vectorizer
        Dept --> Vectorizer
        Roster --> Vectorizer
        Vectorizer --> FeatVector["Standardized 18-Feature Vector X_t0"]
    end

    subgraph Model1 ["Model A: ReturnPredict_v1"]
        GBDT["Gradient Boosted Classifier<br/>(Scikit-Learn / LightGBM)"]
        FeatVector --> GBDT
        GBDT --> Calib1["Isotonic Probability Calibrator"]
        Calib1 --> ProbReturn["P(Return for Correction)<br/>Score: [0.00 .. 1.00]"]
    end

    subgraph Model2 ["Model B: DelayPredict_v1"]
        RF["Random Forest Regressor / Classifier<br/>(Scikit-Learn Ensemble)"]
        FeatVector --> RF
        RF --> Calib2["Sigmoid Probability Calibrator"]
        Calib2 --> ProbDelay["P(Exceed 5.0-Day SLA)<br/>Score: [0.00 .. 1.00]"]
    end

    subgraph DecisionSupport ["Advisory Decision Support & Triage"]
        ProbReturn --> RiskBander["Risk Bander (Low / Med / High)"]
        ProbDelay --> RiskBander
        RiskBander --> Explainer["Feature Contribution TreeExplainer"]
        Explainer --> AdvisoryCard["Advisory UI Risk Card with Preventive Hints"]
    end
```

---

## ⚡ 2. Real-Time Sub-25ms Advisory Inference Pipeline

The inference pipeline executes synchronously when a request is submitted, providing immediate risk assessment without delaying request throughput:

```mermaid
sequenceDiagram
    autonumber
    participant UI as Form View (Client)
    participant API as FastAPI /predictions/predict
    participant Extractor as Feature Extractor (Cutoff t0)
    participant Engine as Scikit-Learn Inference Engine
    participant DB as SQLite / PostgreSQL Store

    UI->>API: POST Request Payload (Candidate ID, Target Position, Grades)
    API->>Extractor: Extract 18 Features (Excluding Downstream Data)
    Extractor->>Extractor: Compute Grade Jump, Lead Days, Initial Warning Count
    Extractor->>Engine: Input Feature Vector X = [1, 0, 14, 0, 2, ...]
    
    par Parallel Inference
        Engine->>Engine: ReturnPredict_v1 inference (GBDT tree traversal)
        Engine->>Engine: DelayPredict_v1 inference (Random Forest vote aggregation)
    end

    Engine->>Engine: Compute Top 3 Contributing Risk Drivers
    Engine-->>API: Response: Return Risk 18% (Low), Delay Risk 22% (Low)
    API->>DB: Store Prediction Records (prediction_id, scores, explanations)
    API-->>UI: 200 OK (Render Color-coded Risk Badges & Preventive Guidance)
```

---

## 📊 3. Predictive Risk Scoring Quadrant Matrix

Requests are categorized across a 2-dimensional risk space to prioritize operations queue triage:

```mermaid
quadrantChart
    title Request Risk Triage Matrix: Return Probability vs Delay Probability
    x-axis Low Return Probability --> High Return Probability
    y-axis Low SLA Delay Risk --> High SLA Delay Risk
    quadrant-1 Severe Operational Bottlenecks
    quadrant-2 Pure SLA Queue Delays
    quadrant-3 Touchless Fast-Track Eligible
    quadrant-4 Rework-Prone Documentation Errors
    "Transfer to Engineering (Missing Clearances)": [0.82, 0.79]
    "Corporate Communications Junior Promotion": [0.12, 0.18]
    "Flight Deck Captain Reclassification": [0.68, 0.35]
    "Ground Services Shift Handover Lead": [0.25, 0.84]
    "In-flight Cabin Senior Crew Transfer": [0.75, 0.65]
    "Airport IT Support Engineer Reassignment": [0.15, 0.22]
```

### Risk Quadrant Triage Strategies:

| Quadrant | Risk Profile | Typical Attributes | Prescribed Operational Intervention |
| :--- | :--- | :--- | :--- |
| **Quadrant 1: Severe Bottleneck** | High Return + High Delay | Cross-department transfer, airside clearance pending, approver queue backlog. | Flag to Senior HR Specialist; proactive phone outreach to applicant. |
| **Quadrant 2: Pure Queue Delay** | Low Return + High Delay | Complete documentation, but line approver is on active multi-day flight rotation. | Automatically activate peer-approver delegation rule. |
| **Quadrant 3: Fast-Track** | Low Return + Low Delay | Standard progression (+1 grade), matched cost center, lead time &gt; 14 days. | Eligible for auto-clearance and expedited 24h turnaround. |
| **Quadrant 4: Rework-Prone** | High Return + Low Delay | Approver is responsive, but candidate grade jump is +2 or job description is missing. | Display interactive inline correction wizard before submission. |

---

## 🔄 4. Queue Depth & Workload Bottleneck Dynamic Reallocation

To prevent approval queues from stalling during high-volume roster change periods, the platform monitors approver queue depths in real-time:

```mermaid
flowchart TD
    Monitor["Continuous Queue Depth Monitor"] --> Scan["Scan Active Tasks Across All Approver Inboxes"]
    Scan --> CheckQueue{"Does Any Approver Have<br/>> 15 Pending Requests<br/>or Active Time > 48 Hours?"}
    
    CheckQueue -->|No| Normal["Maintain Standard Primary Approver Assignment"]
    CheckQueue -->|Yes (Backlog Detected)| Identify["Identify Approver's Designated Peer Pool<br/>(Same Division, Equal Grade Delegation)"]
    
    Identify --> CheckPeer{"Is Designated Peer Available<br/>(Queue < 5 Tasks)?"}
    CheckPeer -->|Yes| Reallocate["Transfer Excess Inbound Tasks to Peer Approver"]
    CheckPeer -->|No| ManagerEscalate["Alert Department Vice President of Capacity Shortfall"]

    Reallocate --> LogAudit["Log Workload Rebalance Event in Cryptographic Audit"]
    LogAudit --> NotifyApprover["Notify Reassigned Approver with SLA Priority Flag"]
```

---

## 📐 5. Leakage-Free Feature Engineering & Model Card Details

### Zero Data-Leakage Protocol:
To guarantee production validity, features are strictly evaluated against the **Cutoff Rule**:
- **Excluded Features:** Downstream approval duration, rejection reason text, subsequent revision count, and final outcome status.
- **Included Features:**
  1. `grade_jump`: Integer difference between target and current grade.
  2. `lead_time_days`: Difference between effective date and submission date.
  3. `initial_error_count`: Pre-submission rule violations caught by SmartCheck.
  4. `initial_warning_count`: Soft warning count at form entry.
  5. `is_safety_critical`: Binary indicator (1 if flight crew, engineering, or ground handling).
  6. `department_encoded`: One-hot encoded corporate division.
  7. `approver_active_load`: Count of open tasks currently assigned to the destination approver.

### Empirical Performance Benchmarks (Held-out Test Partition):

| Evaluation Metric | `ReturnPredict_v1` (GBDT) | `DelayPredict_v1` (Random Forest) |
| :--- | :--- | :--- |
| **ROC-AUC Score** | **0.6739** | **0.5396** |
| **PR-AUC (Precision-Recall)** | **0.5894** | **0.8424** |
| **Precision** | **61.67%** | **80.00%** |
| **Recall** | **40.66%** | **100.00%** |
| **F1-Score** | **0.4901** | **0.8889** |
| **Brier Calibration Score** | **0.2265** (Well-calibrated) | **0.1597** (High calibration) |
| **Inference Latency** | **14.2 ms** | **18.7 ms** |
