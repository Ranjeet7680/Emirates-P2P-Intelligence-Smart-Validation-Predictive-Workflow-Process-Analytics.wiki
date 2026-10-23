# ⚖️ 04. Autonomous 3-Way Matching & Touchless Settlement

This section documents the autonomous 3-way verification architecture, OCR invoice parsing pipeline, multi-parameter tolerance band calculation, and discrepancy escalation protocols.

---

## 📐 1. The 3-Way Cryptographic Matching Triangle

Traditional procure-to-pay settlement relies on manual inspection across three disjointed documents: the **Purchase Order (PO)**, the **Goods Receipt Note (GRN)**, and the **Supplier Invoice**. The matching engine reconciles these data vectors into a unified verification matrix:

```mermaid
flowchart TD
    subgraph PO_Vector ["Vector A: Purchase Order (PO)"]
        PO_ID["PO Number & Revision"]
        PO_Items["Line Items, SKUs & Part Numbers"]
        PO_Qty["Approved Ordered Quantities"]
        PO_Price["Contract Price Matrix (Locked)"]
        PO_Budget["Cost Center & Authorization Code"]
    end

    subgraph GRN_Vector ["Vector B: Goods Receipt Note (GRN)"]
        GRN_ID["GRN / Air Waybill Reference"]
        GRN_Dock["Dubai Airport Warehouse Gate Timestamp"]
        GRN_Qty["Physically Received & Inspected Qty"]
        GRN_QA["Quality Assurance Stamp & Serial #"]
    end

    subgraph Invoice_Vector ["Vector C: Supplier Invoice"]
        INV_ID["Tax Invoice Number & Date"]
        INV_Vendor["Supplier Tax Registration (TRN / VAT)"]
        INV_Qty["Billed Quantities"]
        INV_Price["Billed Unit Prices & Net Total"]
        INV_Bank["Cryptographic IBAN & Bank Match"]
    end

    subgraph MatchEngine ["Autonomous Verification Core"]
        Engine["⚡ Autonomous 3-Way Smart Matcher"]
        TolCheck["Tolerance Band Engine (Price & Qty)"]
        FraudCheck["Vendor Identity & Bank Account Guard"]
    end

    PO_Vector --> Engine
    GRN_Vector --> Engine
    Invoice_Vector --> Engine

    Engine --> TolCheck
    Engine --> FraudCheck

    TolCheck -->|Matched 99.4%| Pass["🟢 Touchless Clearance to SAP Payment Batch"]
    TolCheck -->|Variance > Limit| Fail["🔴 Exception Triage & Human Escalation"]
```

---

## ⚡ 2. Autonomous OCR Ingestion & Cross-Verification Pipeline

Supplier invoices received in PDF, TIFF, or EDI formats are extracted and matched against active purchase orders and delivery records within milliseconds:

```mermaid
sequenceDiagram
    autonumber
    participant Supplier as Aircraft Component Vendor
    participant OCR as Invoice Parser & OCR
    participant Matcher as 3-Way Matching Core
    participant ERP as SAP ERP / Master Data
    participant Finance as Accounts Payable Officer

    Supplier->>OCR: Inbound Invoice PDF (Boeing Brake Assembly Parts)
    OCR->>OCR: Extract Line Items, Net Price, VAT TRN, IBAN, PO Ref
    OCR->>Matcher: Structured Invoice Vector JSON
    
    Matcher->>ERP: Fetch Active PO #45009821 & Warehouse GRN #88012
    ERP-->>Matcher: PO Vector (Qty: 4 units @ $12,500/ea) & GRN (Qty: 4 accepted)
    
    Matcher->>Matcher: Calculate Delta (Quantity: 0%, Unit Price: 0%, Tax: 0%)
    Matcher->>Matcher: Verify Vendor TRN matches Approved Supplier Registry
    
    alt Verification Confidence >= 99.0%
        Matcher->>ERP: Post Instant Financial Clearing (Payment Batch 2026-W42)
        ERP-->>Supplier: Issue Automated Remittance Advice
    else Variance Detected (e.g. Price Drift or Missing GRN)
        Matcher->>Finance: Quarantine Item & Create Discrepancy Ticket with OCR Proof
        Finance->>Supplier: Request Rectified Credit Note
    end
```

---

## 🎚️ 3. Multi-Parameter Tolerance Band Resolution Matrix

The engine applies strict mathematical bounds across price, volume, and tax computations:

```mermaid
flowchart TD
    Start["Invoice Line Item Evaluation"] --> PriceTest{"Unit Price Variance<br/>|P_inv - P_po| == 0?"}
    
    PriceTest -->|Match Exactly| QtyTest{"Quantity Variance<br/>Q_inv <= Q_grn <= Q_po?"}
    PriceTest -->|Price Drift| PriceTol{"Variance <= Contractual<br/>Tolerance (e.g. ±0.5%)?"}
    
    PriceTol -->|Yes (Contracted Fuel/Commodity)| QtyTest
    PriceTol -->|No (Unauthorized Price Hike)| RejectPrice["❌ Block: Unit Price Deviation Exception"]

    QtyTest -->|Match Exactly| TaxTest{"VAT / TRN & Tax Calc<br/>Match UAE Federal Tax Rate?"}
    QtyTest -->|Q_inv > Q_grn| ShortShip{"Partial Delivery Allowed<br/>in Purchase Order terms?"}
    
    ShortShip -->|Yes| SplitInvoice["⚠️ Flag Partial Match: Pay Verified Qty Only"]
    ShortShip -->|No| RejectQty["❌ Block: Over-billing / Missing Delivery Evidence"]

    SplitInvoice --> TaxTest
    TaxTest -->|Valid TRN & Math Correct| BankTest{"Bank IBAN Matches<br/>Approved Master Record?"}
    TaxTest -->|Tax Calculation Error| RejectTax["❌ Block: Tax Calculation Discrepancy"]

    BankTest -->|Verified IBAN| Clear["🟢 Approved for Touchless Automatic Settlement"]
    BankTest -->|Unrecognized IBAN| FraudAlert["🚨 HIGH RISK: Vendor Bank Account Mismatch (Fraud Guard)"]
```

### Mathematical Tolerance Definitions

1. **Unit Price Tolerance ($\Delta P$):**
   $$\Delta P = \frac{|P_{\text{invoice}} - P_{\text{po}}|}{P_{\text{po}}} \times 100\%$$
   - Fixed Component Contracts: $\Delta P = 0.00\%$
   - Variable Jet Fuel / Raw Commodity Contracts: $\Delta P \le \pm 0.50\%$

2. **Quantity Verification ($\Delta Q$):**
   $$\text{Condition: } Q_{\text{invoice}} \le Q_{\text{grn}} \le Q_{\text{po}}$$
   *Over-invoicing ($Q_{\text{invoice}} > Q_{\text{grn}}$) triggers immediate payment quarantine.*

3. **Tax Validation:**
   $$\text{VAT}_{\text{expected}} = \text{Net Total} \times 0.05 \quad (\pm 0.01\text{ AED rounding})$$

---

## 🚦 4. Invoice Exception Triage & Discrepancy Finite State Machine

When a mismatch is flagged, the platform routes the case through a structured exception resolution lifecycle:

```mermaid
stateDiagram-v2
    [*] --> Ingestion_Verification : Inbound Invoice Received
    Ingestion_Verification --> Auto_Cleared : 3-Way Match = 100%
    Ingestion_Verification --> Discrepancy_Quarantine : Variance Detected

    state Discrepancy_Quarantine {
        Price_Variance : Unit Price Higher Than PO Contract
        Quantity_Shortfall : Invoiced > Physically Received (GRN)
        Missing_Goods_Receipt : Invoice Arrived Prior to Warehouse Receiving
        Vendor_Master_Mismatch : Unverified IBAN or Inactive TRN
    }

    Discrepancy_Quarantine --> Supplier_Rework : Automated Clarification Sent to Supplier
    Discrepancy_Quarantine --> Procurement_Review : Assigned to Sourcing Buyer
    
    Supplier_Rework --> Credit_Note_Received : Supplier Issues Rectified Invoice
    Procurement_Review --> PO_Amendment_Approved : Buyer Authorizes Legitimate Variance
    Procurement_Review --> Invoice_Rejected : Discrepancy Disputed & Rejected

    Credit_Note_Received --> Ingestion_Verification : Re-evaluate Ingestion
    PO_Amendment_Approved --> Auto_Cleared : PO Vector Updated
    Auto_Cleared --> SAP_Payment_Batch : Release Funds
    Invoice_Rejected --> [*]
    SAP_Payment_Batch --> [*]
```
