# Purchase Budget Tracker Solution

## Solution Purpose
A comprehensive Purchase Contract Management System that enables organizations to manage suppliers, purchase contracts, and contract budgets with automated approval workflows for budget modifications.

## Main Components
1. **CAP Application**: Full-stack application with backend services and focused SAP Fiori elements UI for budget management
2. **Approval Workflow**: n8n workflow process for finance team approval of budget changes

## CAP Application: Purchase Contract Management

**Purpose**: Core application for managing suppliers, purchase contracts, and budgets with integrated approval request functionality, featuring a dedicated budget management interface.

**Main Features**:
- Complete backend services for suppliers, contracts, and budgets
- Focused budget management UI with comprehensive budget tracking
- Budget change request initiation and tracking
- Real-time budget utilization monitoring
- Integration with approval workflow process

**Storyboard Diagram**:
```
[Suppliers] ──→ [Purchase Contracts] ──→ [Contract Budgets] ←── [Budget Management UI]
     │                    │                      │                        │
     │                    │                      ▼                        │
     │                    │              [Budget Change Requests] ←───────┘
     │                    │                      │
     │                    │                      ▼
     └────────────────────┴──────────── [Finance Approval Process]
```

## Data Model

**Suppliers Entity**:
- ID (UUID, primary key)
- supplierCode (String, semantic key)
- name (String)
- contactEmail (String)
- contactPhone (String)
- address (String)
- status (String) - Active/Inactive
- createdAt, modifiedAt (managed fields)

**PurchaseContracts Entity**:
- ID (UUID, primary key)
- contractNumber (String, semantic key)
- title (String)
- supplier (Association to Suppliers)
- startDate (Date)
- endDate (Date)
- status (String) - Draft/Active/Expired/Terminated
- description (String)
- budgets (Composition of ContractBudgets)
- createdAt, modifiedAt (managed fields)

**ContractBudgets Entity**:
- ID (UUID, primary key)
- contract (Association to PurchaseContracts)
- budgetCategory (String)
- targetAmount (Decimal)
- spentAmount (Decimal)
- currency (String)
- utilizationPercentage (Decimal, calculated: spentAmount/targetAmount * 100)
- status (String) - Active/Pending Change/Approved
- changeRequests (Composition of BudgetChangeRequests)

**BudgetChangeRequests Entity**:
- ID (UUID, primary key)
- budget (Association to ContractBudgets)
- requestedBy (String)
- currentTargetAmount (Decimal)
- newTargetAmount (Decimal)
- justification (String)
- requestDate (DateTime)
- status (String) - Pending/Approved/Rejected
- approvedBy (String)
- approvalDate (DateTime)
- comments (String)

## Technology Stack
- Backend: Node.js with SAP Cloud Application Programming Model (CAP)
- Database: SQLite (development), SAP HANA Cloud (production)
- Frontend: SAP Fiori elements with SAPUI5 (Budget Management UI only)
- Authentication: SAP Authorization and Trust Management
- Workflow: n8n for approval processes

## UI Application Focus: Budget Management
**Primary UI**: Contract Budget Management application featuring:
- List Report: Overview of all contract budgets with filtering and search
- Object Page: Detailed budget view with utilization charts and change request history
- Budget change request creation and tracking
- Real-time budget utilization visualization
- Integration with approval workflow status

## Approval Workflow Process
**Purpose**: Automated workflow to handle budget change approvals by the finance team.

**Process Flow**:
1. User requests budget change through Budget Management UI
2. System creates BudgetChangeRequest record
3. n8n workflow triggers automatically via API
4. Workflow sends approval request to finance team
5. Finance team reviews and approves/rejects
6. Upon approval, workflow updates target amount via CAP API
7. System updates budget status and sends confirmation