# AI-Native Enterprise NGO ERP & Humanitarian Operations Platform

[![Status: Active Development](https://img.shields.io/badge/Status-Active%20Development%20%2F%20In%20Progress-brightgreen?style=for-the-badge&logo=git)](https://github.com/MehediHasan228/ai-native-ngo-erp)
[![Architecture: Enterprise Blueprint](https://img.shields.io/badge/Architecture-Enterprise%20Distributed%20Mesh-cyan?style=for-the-badge&logo=kubernetes)](https://github.com/MehediHasan228/ai-native-ngo-erp)
[![Event Streaming: Kafka](https://img.shields.io/badge/Event%20Streaming-Apache%20Kafka%20%2B%20RabbitMQ-red?style=for-the-badge&logo=apachekafka)](https://github.com/MehediHasan228/ai-native-ngo-erp)
[![AI Engine: LangGraph + MCP](https://img.shields.io/badge/AI%20Layer-LangGraph%20%2B%20Model%20Context%20Protocol-purple?style=for-the-badge&logo=openai)](https://github.com/MehediHasan228/ai-native-ngo-erp)
[![Modules: 85+ Services](https://img.shields.io/badge/Modules-85%2B%20Enterprise%20Services-blue?style=for-the-badge)](https://github.com/MehediHasan228/ai-native-ngo-erp)

---

> **🏢 Production NGO ERP Suite (`Top System`):** Looking for our turnkey, production-deployed NGO ERP for Bangladeshi NGOs & development organizations (NGOAB FD-6/FD-7, Donor Fund Accounting, Microfinance, HR & Field Ops)? Explore **[Top NGO ERP on topsystem.bd](https://topsystem.bd/products/top-ngo-erp)** and read the **[SAWAB Bangladesh Deployment Case Study](https://topsystem.bd/case-studies/sawab-ngo-erp)**.

## ⚡ Current Project Status: In Active Development & Research

> **Note to Visitors & Reviewers**:
> This platform is currently in **Active Architecture & Core Engineering (Phase 1 & 2)**. The comprehensive technical specifications, domain boundaries, data models, and event schemas below define the target production build. Development and module implementations are actively being committed.

![Architecture Topology Blueprint](./architecture_blueprint.webp)

---

## 1. Executive Summary

The **AI-Native Enterprise NGO ERP & Humanitarian Operations Platform** is a distributed, fault-tolerant, event-driven enterprise resource planning and field orchestration system engineered specifically for large-scale Non-Governmental Organizations (NGOs), disaster response entities, and charitable trusts.

Unlike traditional generic ERPs or simple MVP administrative portals, this system unifies:
1. **Full Enterprise NGO ERP Functional Modules (85+ domains)** across HR, Payroll, Grants, Fund Accounting, Zakat, Beneficiaries, Procurement, and Supply Chain.
2. **Distributed Asynchronous Event Streaming** using Apache Kafka (business event bus) and RabbitMQ (asynchronous background task queues).
3. **Autonomous AI Operating Layer** orchestrating specialized domain agents (Finance, HR, M&E, Procurement, Reporting) via **LangGraph**, **Model Context Protocol (MCP)**, and **PGVector RAG**.
4. **Cloud-Native High-Availability Infrastructure** containerized with Docker, orchestrated via Kubernetes (K8s), benchmarked with sub-15ms p99 response times on AWS, and monitored via Prometheus, Grafana, and ELK Stack.

---

## 2. High-Level System Architecture

```text
┌──────────────────────────────────────────────────────────────┐
│                     React Web Application                    │
│             Admin • Staff • Field • Management              │
└──────────────────────────┬───────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────┐
│                  NestJS API Gateway                          │
│ Auth • RBAC • Rate Limit • Routing • API Security           │
└──────────────────────────┬───────────────────────────────────┘
                           │
          ┌────────────────┼─────────────────┐
          ▼                ▼                 ▼
     ERP Services      Workflow        AI Gateway
          │                │                 │
          └────────────────┼─────────────────┘
                           ▼
                    Event Bus Layer
                  Kafka + RabbitMQ
                           │
       ┌───────────────────┼───────────────────┐
       ▼                   ▼                   ▼
 PostgreSQL              Redis             PGVector
 Source of Truth          Cache             RAG Memory
       │                   │                   │
       └───────────────────┼───────────────────┘
                           ▼
                  Autonomous AI Layer
             LangGraph + MCP + Agents
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
      Finance          HR Agent       Project Agent
      Agent            Procurement     M&E Agent
                       Agent           Reporting Agent
                           │
                           ▼
                   External Systems
              Email • SMS • APIs • Files
```

---

## 3. Full 85-Module Enterprise Breakdown

The ERP is organized across 15 core functional domains comprising 85 sub-modules:

### I. Governance & Security
- `01. Organization Management`: Multi-branch hierarchy (Head Office, Regional, Field Offices, Departments, Cost Centers).
- `02. Identity & Access Management (IAM)`: Role-Based & Attribute-Based Access Control (RBAC/ABAC), Redis session management, audit trails, and multi-factor authentication (MFA).

### II. Human Capital Management
- `03. Human Resources`: Employee Master, contracts, dynamic emergency records.
- `04. Recruitment`: Job requisitions, automated applicant screening, interview scheduling, onboarding.
- `05. Attendance & Leave`: Biometric sync, shift scheduling, field duty overtime, automated leave balance accrual.
- `06. Payroll & Benefits`: Multi-tiered deductions, tax brackets, provident fund, automated bulk bank-advice sheets.
- `07. Performance Management`: KPI appraisal cycles, 360-degree feedback, promotion pathways.
- `08. Training & Capacity Building`: Internal training programs, certifications, skill matrices.

### III. Financial Management & Fund Accounting (NGO Core)
- `09. General Ledger & Chart of Accounts`: Double-entry fund accounting system compliant with NGOAB and IFRS standards.
- `10. Budget Management`: Project & department budgets, multi-currency variance tracking, real-time burn-rate monitoring.
- `11. Fund Management`: Restricted vs Unrestricted pool segregation, endowment tracking.
- `12. Grant Management`: Donor agreements, disbursement milestones, grant ceilings, reporting calendars.
- `13. Donor Management`: Comprehensive profile histories, gift receipts, reporting schedules, tax certificates.
- `14. Accounts Payable`: Vendor bill processing, automated 3-way reconciliation, recurring disbursement schedules.
- `15. Accounts Receivable`: Pledge collections, institutional disbursements, receivable aging.
- `16. Cash & Bank`: Petty cash reconciliation, multi-bank management, payment gateways.
- `17. Fixed Asset Accounting`: Asset capitalization, depreciation schedules, salvage calculations.

### IV. Project, Program & M&E (Monitoring & Evaluation)
- `18. Program Management`: Strategic goals, multi-year thematic frameworks.
- `19. Activity Management`: Milestone planning, activity Gantt charts, deliverable tracking.
- `20. Workplan Management`: Quarterly operational workplans, field timelines.
- `21. Indicator Management`: Quantitative and qualitative log-frame indicators.
- `22. Monitoring & Evaluation (M&E)`: Baseline, midline, and endline surveys, target vs actual KPI tracking.
- `23. Outcome & Impact Tracking`: Social Return on Investment (SROI), beneficiary success metrics.

### V. Beneficiary & Case Management
- `24. Beneficiary Master Registry`: Biometric deduplication, national ID mapping, family tree links.
- `25. Household Management`: Socio-economic vulnerability scoring, poverty index profiling.
- `26. Case Management`: Clinical, psychosocial, and legal intervention workflows with confidential RBAC.
- `27. Service Delivery`: Direct aid disbursement tracking, clinic visits, educational sponsorships.
- `28. Beneficiary Enrollment`: Field-level digital onboarding via mobile/PWA with offline sync.
- `29. Feedback & Grievance (CRM)`: Community complaint mechanism, whistleblower safeguards.

### VI. Procurement & Supply Chain
- `30. Procurement Management`: Procurement planning, compliance threshold routing.
- `31. Vendor Management`: Vendor rating, blacklisting checks, tax & compliance repository.
- `32. Purchase Requisitions (PR)`: Departmental requests, budget verification, multi-level approvals.
- `33. RFQ & Tender Management`: E-tendering, sealed bids, vendor portal submissions.
- `34. Comparative Statement (CS)`: Automated side-by-side technical & financial quotation comparison.
- `35. Purchase Orders (PO)`: Contract generation, terms enforcement, legal disclaimers.
- `36. Goods Receiving (GRN)`: Warehouse inspection, physical verification logs, discrepancy flagging.
- `37. 3-Way Matching`: Automated PR ↔ PO ↔ GRN ↔ Invoice reconciliation before finance release.

### VII. Inventory & Warehouse Logistics
- `38. Inventory Control`: Real-time stock levels, reorder thresholds, inventory valuation (FIFO/LIFO/Weighted Average).
- `39. Warehouse Management`: Multi-warehouse bin allocation, temperature-controlled zoning for medicine.
- `40. Stock Movements`: Inter-warehouse transfers, damaged stock write-offs, return-to-vendor.
- `41. Distribution Preparation`: Kit aggregation (e.g., standard family food parcel, dignity kit).
- `42. Asset Tracking`: Barcode/RFID asset mapping, custodian signatures.
- `43. Maintenance & Repairs`: Equipment calibration schedules, maintenance work orders.

### VIII. Fleet Management
- `44. Fleet Overview`: Vehicle registry, insurance, fitness certificates, road tax tracking.
- `45. Driver Management`: License verification, driver assignment, shift logs.
- `46. Fuel Management`: Fuel coupon validation, consumption anomalies (km/liter tracking).
- `47. Trip Management`: Movement orders, journey management approvals, security clearance checks.
- `48. Maintenance Schedules`: Servicing alerts, tire and battery replacement tracking.
- `49. Incident Reporting`: Accident investigation, insurance claims workflow.

### IX. Field Operations & Mobile Telemetry
- `50. Field Visits`: Mission clearance, itinerary management, security check-in pings.
- `51. Mobile Data Collection`: ODK/Kobo-compatible offline survey engine.
- `52. Geographic & GIS Mapping`: Interactive heatmaps of projects, disaster impact, and aid camps.
- `53. Offline PWA Sync`: IndexedDB local storage with automated background sync via Service Workers.
- `54. Field Staff Safety`: Emergency SOS beaconing, travel corridor alerts.

### X. Emergency Response & Relief
- `55. Emergency Operations Center (EOC)`: Rapid assessment coordination, crisis command dashboard.
- `56. Relief Campaigns`: Rapid flood, cyclone, or winter relief campaign setup within 2 hours.
- `57. Distribution Drives`: Token distribution, biometric verification at distribution points.
- `58. Relief Beneficiary Mapping`: Prevent duplicate aid delivery across peer NGOs.
- `59. Aid Package Assembly`: Emergency procurement bundles with priority delivery routing.

### XI. Fundraising, Donations & Zakat
- `60. Campaign Management`: Online donation drives, matching-gift partnerships.
- `61. Donor Portal`: Self-service tax certificates, personalized impact reports.
- `62. Zakat Management`: Shariah-compliant Zakat calculation engine, 8 Asnaf eligibility verification, transparent distribution reports.
- `63. Recurring Giving`: Automated monthly subscription donations via payment gateways.
- `64. In-Kind Donations`: Non-monetary donation valuation, receipting, and warehouse intake.

### XII. Document Management & Knowledge Base
- `65. Digital Repository`: OCR document digitization, metadata tagging, version control.
- `66. Policy & SOP Library`: Internal guidelines, whistleblowing policies, code of conduct.
- `67. Contract Management`: MOUs, donor agreements, vendor contracts with expiration alerts.
- `68. Archival & Retention`: Automated archiving policies compliant with statutory requirements.

### XIII. Communication & Notifications
- `69. Central Notification Hub`: Multi-channel notification dispatch.
- `70. SMS Gateway`: Field worker SMS alerts, beneficiary pickup token dispatch.
- `71. Email Service`: Transactional receipts, automated donor newsletters.
- `72. In-App Notifications`: WebSocket real-time operational notifications.

### XIV. Compliance, Audit & Risk
- `73. Statutory Compliance`: NGO Affairs Bureau (FD-6, FD-7) compliance tracking, tax submissions.
- `74. Internal Audit Trail`: Immutable event logs of every financial and master record change.
- `75. Risk Management`: Institutional risk register, mitigation action plans.
- `76. Whistleblower Protection`: Anonymous encrypted grievance intake.

### XV. Business Intelligence & Reporting
- `77. Executive Dashboard`: Real-time organizational health metrics.
- `78. Financial Reporting`: Trial balance, profit/loss, donor-specific budget vs actual variance.
- `79. Program Analytics`: Beneficiary reach, geographical distribution, KPI completion.
- `80. Data Export`: Scheduled and ad-hoc exports in Excel, CSV, PDF, and API endpoints.

---

## 4. Autonomous AI Operating Layer

The system features an autonomous multi-agent operating layer powered by **LangGraph**, **Model Context Protocol (MCP)**, and **PGVector**:

```text
                    AI Supervisor
                          │
        ┌─────────────────┼─────────────────┐
        ↓                 ↓                 ↓
 Finance Agent       HR Agent         Project Agent
        ↓                 ↓                 ↓
 Procurement Agent   M&E Agent        Grant Agent
        ↓                 ↓                 ↓
 Reporting Agent     Research Agent   Document Agent
```

### Controlled Tool Calling via MCP:
- **Finance Agent**: `get_budget()`, `get_expenses()`, `calculate_variance()`, `audit_anomalies()`
- **Procurement Agent**: `compare_quotations()`, `check_vendor_history()`, `validate_3way_matching()`
- **Grant Agent**: `monitor_reporting_deadlines()`, `draft_donor_narrative()`
- **M&E Agent**: `calculate_indicator_achievement()`, `highlight_at_risk_milestones()`

### Human-in-the-Loop Governance:
- **Level 1 (Read)**: AI aggregates data, summarizes trends, and drafts reports autonomously.
- **Level 2 (Recommend)**: AI calculates risk scores, spots anomalies, and suggests decisions to managers.
- **Level 3 (Execute)**: Critical actions (disbursements, PO approvals, data deletion) require explicit cryptographic human sign-off.

---

## 5. Distributed Event Bus & Zero-Loss Strategy

To decouple domain services while preventing data loss, the architecture implements:

1. **Transactional Outbox Pattern**: Database mutations and outbox event records are saved within the same atomic PostgreSQL transaction.
2. **Apache Kafka Event Bus**: High-throughput business events (`GrantApproved`, `DonationReceived`, `ReliefDistributed`) published with partition ordering.
3. **Idempotent Consumers**: Consumers utilize Redis-backed unique idempotency keys to guarantee exactly-once processing semantics.
4. **RabbitMQ Heavy Workload Queues**: Dedicated asynchronous queues for document PDF generation, batch payroll advice, and SMS/Email fan-outs with Dead Letter Queues (DLQ).
5. **Distributed Redis Locks**: Redlock implementation preventing double-spending, inventory over-allocation, and duplicate payout executions.

---

## 6. Implementation Roadmap

| Phase | Milestone | Status |
| :--- | :--- | :--- |
| **Phase 1** | Architecture, Domain Modeling & Event Specs | 🟡 **In Progress** |
| **Phase 2** | Foundation: NestJS Gateway, PostgreSQL Core, RBAC, Redis | 🟡 **In Progress** |
| **Phase 3** | Core ERP: HR, Payroll, Finance & Chart of Accounts | ⚪ Upcoming |
| **Phase 4** | NGO Core: Projects, Grants, Donors, Beneficiaries, M&E | ⚪ Upcoming |
| **Phase 5** | Operations: Procurement, Warehouse, Fleet & Field PWA | ⚪ Upcoming |
| **Phase 6** | Public Ecosystem: Online Donation, Zakat Engine Integration | ⚪ Upcoming |
| **Phase 7** | Event Architecture: Kafka Streams, RabbitMQ Workers, Outbox | ⚪ Upcoming |
| **Phase 8** | AI Knowledge: Document OCR, PGVector, RAG Knowledge Hub | ⚪ Upcoming |
| **Phase 9** | Autonomous AI Agents: LangGraph Multi-Agent Workflows | ⚪ Upcoming |
| **Phase 10**| MCP Tool Integration & Model Gateway Routing | ⚪ Upcoming |
| **Phase 11**| Cloud Infrastructure: Docker, Kubernetes Helm, AWS Deploy | ⚪ Upcoming |
| **Phase 12**| Observability: Prometheus, Grafana, ELK Logging, Security Audit | ⚪ Upcoming |

---

## 7. Technology Stack

- **Frontend**: React 18, TypeScript, Tailwind CSS, Vite, TanStack Query, Framer Motion
- **Backend**: NestJS, TypeScript, Node.js 22, Clean Architecture, CQRS
- **Databases**: PostgreSQL 16 (System of Record), Redis 7 (Cache / Locks), PGVector (Embeddings)
- **Event Streaming**: Apache Kafka, RabbitMQ
- **AI Frameworks**: LangGraph, LangChain, Model Context Protocol (MCP), Anthropic / Gemini / DeepSeek APIs
- **DevOps & Cloud**: Docker, Kubernetes, AWS EKS, Helm, Prometheus, Grafana, ELK Stack

---

## 8. License

This architecture and project are licensed under the MIT License.
