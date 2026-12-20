# Talenza HR Solutions — Learning & Certification Reimbursement

**Industry:** HR-Tech & Workforce Services  
**Environment:** Salesforce Developer Edition  
**Personas:** Admin (Owner), Test User A (Finance), Test User B (Manager), Test User C (Employee)

## Data Model (Epic A & B)
- **Custom Objects:** `Employee Budget`, `Certification Catalog`, `Reimbursement Request` (Master-Detail to `Employee Budget`), `Reimbursement Line Item`, `Payment Detail` (Lookup).
- **Queue:** `Finance_Verification_Queue` assigned to `Payment Detail`.
- **Duplicate/Matching Rules:** Exact match rule blocking duplicate `Certification Catalog` names.
- **Bulk Data Import:** Sample catalog records upserted via Data Import Wizard (0 duplicates, 0 failures).

## Multi-Tier Security Model (Epic C)
- **Role Hierarchy:** `HR & Finance Admin` (User A) → `Department Manager` (User B) → `Employee` (User C).
- **OWD:** `Employee Budget` & `Payment Detail` set to **Private**; `Certification Catalog` set to **Public Read Only**.
- **FLS & Permission Set:** Protected payment fields (`Account Number`, `IFSC Code`) hidden from standard profiles and granted exclusively via Permission Set to User A.
- **Field History Tracking:** Enabled on `Payment Detail`.

## Declarative Automation (Epic D)
- **Validation Rules:** `Require_Certificate_On_Submit` and `Positive_Requested_Amount`.
- **Approval Process:** `Reimbursement Request Approval` routing submitted requests to Manager (`Test User B`).
- **Record-Triggered Flow:** `Auto Create Payment Detail` creates a `Pending` `Payment Detail` record when Status becomes `Approved for Payout`.
- **Screen Flow:** `Quick Submit Reimbursement` provides a guided form for creating draft requests.

## Reports & Dashboards (Epic H)
- **Reports:** `Reimbursement Requests by Status` and `Payment Verification Status`.
- **Dashboard:** `Talenza HR Reimbursement Dashboard` (Vertical Bar Chart & Donut Chart).
