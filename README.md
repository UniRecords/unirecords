# UniRecord: Unified Student Records, Verification & Workflow Hub

**Course:** UUY-CSC 412, Department of Computer Science, University of Uyo (UNIUYO)
**Team:** Group I (19 Final-Year Computer Science Students)
**Target Final Milestone:** v1.0.0 Release (February 10, 2027)

UniRecord is a privilege-controlled, institution-wide student records sharing and digital clearance platform developed for the University of Uyo. It enables students to upload academic and payment documentation once for authorized access across Academic Departments, Faculty Offices, and the Records Unit.

---

## 1. Problem Addressed, Aim & Objectives

### Problem Addressed
At the University of Uyo, student-lifecycle transactions are distributed across disconnected web portals:
- `students.uniuyo.edu.ng` (course registration, semester results, Remita invoices)
- `uniuyo.edu.ng/iportals/` (e-receipts and Academic Request Forms)
- `admissions.uniuyo.edu.ng` (admissions)
- `cbt.uniuyo.edu.ng` (Computer-Based Test portal)
- `exchange.etx.ng` (external transcript exchange)

Despite digital fee collection and portal registration, departmental academic workflows remain manual and paper-bound. Students must print their Electronic Course Registration Form in quadruplicate (four physical copies) and physically circulate documents to obtain wet-ink signatures and stamps from the Examination Officer, Head of Department, and Faculty Officer within two weeks of resumption. Additionally, the Records Unit requires timely access to verified student files to sustain the university's 72-hour transcript accessibility target following the clearance of over 250 transcript requests in less than one month.

### Aim
To design, build, test, and document a standalone-first, privilege-controlled student records sharing and digital clearance web application that eliminates redundant document submissions and prepares for future federation with UNIUYO's main university portal.

### Specific Objectives
1. **Upload-Once Record Vault:** Implement a versioned digital repository storing student records once with SHA-256 deduplication and metadata tagging for authorized multi-office reuse.
2. **Automated Extraction & Validation:** Deliver an asynchronous OCR and PDF parsing pipeline using `pdfplumber` (MIT) and `OCRmyPDF` (MPL-2.0) with Tesseract/PaddleOCR fallback to flag matriculation, course code, credit unit, and Remita RRR discrepancies.
3. **Configurable Workflow & SLA Engine:** Build a deterministic state-machine engine handling course clearances and Academic Request Forms (suspension, resumption, credit adjustments, fee transfers, portal re-opening) with 48-hour SLA escalation tracking.
4. **Privilege-Based Access & Auditability:** Enforce hierarchical, scoped RBAC across Students, Departments, Faculty Office, Records Unit, DPO/Auditor, and System Administrators, backed by an append-only hash-chained audit ledger and Ed25519 QR-verifiable clearance certificates.
5. **Standalone Delivery & Portal Integration Readiness:** Package a reproducible Docker Compose standalone deployment alongside versioned OpenAPI v1 integration stubs (`RemitaAdapter`, ETX.NG manifest export, and OAuth 2.0/OIDC SSO placeholders) for future main portal integration.
6. **Compliance & Verification:** Produce an NDPA 2023 / GAID (2025) Data Protection Impact Assessment (DPIA) and verify system integrity through automated unit, integration, RBAC, E2E, and load tests using synthetic data only.

---

## 2. Technologies Used & System Features

### Technology Stack
| Layer | Tool / Technology | License / Notes |
| --- | --- | --- |
| **Backend API** | FastAPI 0.168.4 (Python 3.12/3.13, uv), Pydantic v2, Uvicorn, HTTPX | MIT |
| **ORM & Migrations** | SQLAlchemy 2.x, Alembic | MIT |
| **Database** | PostgreSQL 18.7 (SCRAM auth, `uuidv7()`, `WITHOUT OVERLAPS`, `RETURNING OLD/NEW`) | PostgreSQL License |
| **Queue & Cache** | Redis + Celery / ARQ | Open-source |
| **Born-Digital PDF Parsing** | `pdfplumber` | MIT (`PyMuPDF` / AGPL-3.0 is strictly banned) |
| **Scanned Receipt OCR** | `OCRmyPDF` + Tesseract / PaddleOCR | MPL-2.0 (100% local processing) |
| **Frontend Web UI** | React + TypeScript + Vite SPA | MIT (Nginx static build) |
| **Testing & QA** | `pytest`, `HTTPX`, `Vitest`, `Playwright`, `k6` / `Locust` | Open-source |
| **Modelling & Diagrams** | Draw.io (`.drawio` source files), Mermaid | Free |
| **Containers & CI/CD** | Docker Compose, GitHub Actions | Free / GitHub Student Pro quotas |
| **Version Control & Scrum** | Git, GitHub, GitHub Projects | Free / GitHub Student Pro |

### Core System Features
- **Canonical Upload-Once Vault:** Students upload PDFs/receipts once; authorized offices view the same underlying record via scoped privileges.
- **Deterministic Approval State Machine:** Routes requests across `VALIDATING`, `NEEDS_TRIAGE`, `PENDING_ADVISER`, `PENDING_EXAM_OFFICER`, `PENDING_HOD`, `PENDING_FACULTY`, `RETURNED_TO_STUDENT`, `SLA_BREACHED`, `CLEARED`, and `REVOKED`.
- **Cryptographic Verification:** Generates single-page printable QR-verifiable clearance slips signed with Ed25519; public `/verify/{token}` endpoint exposes minimal non-PII validity data.
- **Records Unit Dossier Builder:** Tracks a 72-hour target countdown and exports verified dossiers (JSON/CSV/ZIP manifest) supporting external ETX.NG handoff.
- **Append-Only Audit Ledger:** Logs every state change and access event using PostgreSQL 18 `RETURNING OLD.*, NEW.*` into a hash-chained `audit_events` table.
- **NDPA 2023 / GAID (2025) DSR Module:** Supports Data Subject Requests (`ACCESS`, `RECTIFY`, `ERASE`, portability export) with academic `legal_hold` controls.

---

## 3. System Architecture

UniRecord uses a **Modular Monolith** (11 FastAPI packages: `auth`, `records`, `workflow`, `ocr`, `validation`, `signing`, `audit`, `notifications`, `analytics`, `dsr`, `integrations`) paired with async Redis workers and an Integration Adapter Layer.

*Diagram source files (`.drawio`) and exported PNGs are maintained in `docs/diagrams/`.*

### Phase 1: Standalone Docker Compose Deployment (Local PC / Faculty LAN)
```text
+---------------------------------------------------------------------------------+
|  [Student / Adviser / Exam Officer / HOD / Faculty / Records Unit Browsers]     |
|                                       | (HTTPS / LAN)                           |
|                                       v                                         |
|                            [Nginx Reverse Proxy + Static]                       |
|                            /                             \                      |
|                           v                               v                     |
|         [React + TS SPA (Vite)]                [FastAPI 0.168.4 API (Uvicorn)]  |
|         (Role-Scoped Consoles)                 (11 Modular Packages + OpenAPI)  |
|                                                    |          |           |     |
|                                      +-------------+          v           v     |
|                                      v               [Redis + Worker]  [Local   |
|                           [PostgreSQL 18.7]          (OCR, 48h SLA,     Vault   |
|                           (uuidv7, SCRAM,             Notifications)    Volume] |
|                            audit_events)                                        |
+---------------------------------------------------------------------------------+
```

### Phase 2: Target Central Portal Federation (Config Swap via Adapter Layer)
```text
[students.uniuyo.edu.ng] --> (OAuth 2.0 / OIDC SSO)   --> [UniRecord API Gateway]
[Remita Live API]        --> (Bursary RRR GET Check)  --> [RemitaAdapter]
[ETX.NG Handoff]         <-- (Transcript Manifest)    <-- [Records Unit Module]
```

---

## 4. Repository Structure

```text
unirecord/
├── .github/
│   ├── CODEOWNERS
│   ├── PULL_REQUEST_TEMPLATE.md
│   ├── ISSUE_TEMPLATE/
│   │   ├── feature.yml
│   │   ├── bug.yml
│   │   └── fieldwork_compliance.yml
│   └── workflows/
│       ├── ci-backend.yml
│       ├── ci-frontend.yml
│       ├── ci-security.yml
│       └── release.yml
├── docs/
│   ├── requirements.md
│   ├── system-design.md
│   ├── meeting-notes.md
│   ├── architecture/deployment-phases.md
│   ├── adr/
│   ├── api/openapi.json
│   ├── compliance-ndpa/
│   ├── diagrams/
│   ├── fieldwork/
│   ├── scrum/
│   └── user-manuals/
├── backend/
│   ├── pyproject.toml
│   ├── uv.lock
│   ├── Dockerfile
│   ├── migrations/
│   └── app/
│       ├── main.py
│       ├── core/
│       ├── db/
│       ├── workers/
│       └── modules/
│           ├── auth/
│           ├── records/
│           ├── workflow/
│           ├── ocr/
│           ├── validation/
│           ├── signing/
│           ├── audit/
│           ├── notifications/
│           ├── analytics/
│           ├── dsr/
│           └── integrations/
├── frontend/
│   ├── package.json
│   ├── package-lock.json
│   ├── Dockerfile
│   ├── vite.config.ts
│   └── src/
│       ├── api/
│       ├── components/
│       └── features/
├── infra/
├── tests/
├── docker-compose.yml
└── README.md
```

---

## 5. Installation & Running Instructions

### Prerequisites
- Docker and Docker Compose (or Linux / Windows WSL2 / macOS equivalent)
- Minimum host recommendation for standalone LAN deployment: x86_64, 4 CPU cores, 8 GB RAM, 50 GB+ SSD

### Standalone Local Setup
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd unirecord
   ```
2. Create the environment configuration file from the template and populate unique local secrets (`SECRET_KEY`, database credentials, Ed25519 signing keys):
   ```bash
   cp .env.example .env
   ```
3. Build and start the stack:
   ```bash
   docker compose up -d --build
   ```
4. Apply database migrations (Alembic) and load initial synthetic seed data inside the backend container.

### Data Hygiene & Security Notice
- Never commit `.env`, `*.pem`, `*.key`, `storage/`, `*.dump`, `*.sql.gz`, or real student records.
- Use synthetic fixtures exclusively in development, testing, and demonstrations.

---

## 6. Team Members & Ownership Matrix (Group I)

| Role ID | Squad | Role Title | Member | Primary Owned Paths | GitHub Username |
| --- | --- | --- | --- | --- | --- |
| **R01** | S1: Platform & API | Team Lead, Scrum Master & Architect | Tom Dominion Uduak | `.github/`, `backend/app/main.py`, `docs/adr/`, `docs/scrum/`, `backend/migrations/`, `backend/app/db/` | `@DMinor279` |
| **R02** | S1: Platform & API | Integration Testing Eng. | Abang ThankGod Michael | `tests/backend/integration/` | `@tgbandz` |
| **R03** | S1: Platform & API | Identity, RBAC & Delegation Eng. | Asuquo Favour Idorenyin | `backend/app/modules/auth/` | `@<username>` |
| **R04** | S1: Platform & API | Identity & Access Security Eng. | Mfonabasi Chosen Joshua | Auth tests (with R03, R16) | `@mfonabasichosen` |
| **R05** | S1: Platform & API | Canonical Vault & Integration Eng. | Bebebaraseigha Shalom Bolo | `backend/app/modules/records/`, `.../integrations/`, `infra/`, `docker-compose*.yml`, `.github/workflows/` | `@shalombebx` |
| **R06** | S2: OCR, Validation & Crypto | Born-Digital PDF Parser Eng. | Enoch Daniel Elijah | `backend/app/modules/ocr/pdf_parser.py` | `@Enochgif` |
| **R07** | S2: OCR, Validation & Crypto | Scanned Receipt OCR Pipeline Eng. | Udunwoke Obinna Samuel | `backend/app/modules/ocr/receipt_ocr.py`, `.../workers/` | `@Gentle-obi` |
| **R08** | S2: OCR, Validation & Crypto | Deterministic Validation Engine Eng. | Essien Jonathan Victor | `backend/app/modules/validation/`, `backend/app/modules/workflow/` | `@Jonzing20` |
| **R09** | S2: OCR, Validation & Crypto | Crypto Signing, QR & Audit Ledger Eng. | Divine Emem Timothy | `backend/app/modules/signing/`, `.../audit/` | `@dee23118` |
| **R10** | S3: Frontend & UX | Frontend Lead & Design System Eng. | Eddy Edet John | `frontend/src/components/`, `frontend/src/api/` | `@<username>` |
| **R11** | S3: Frontend & UX | Student Self-Service Portal Eng. | Goodnews Uko Udoffia | `frontend/src/features/student/` | `@goodnewsudoffia63-jpg` |
| **R12** | S3: Frontend & UX | Departmental Review Console Eng. | Kufre Michael Udoette | `frontend/src/features/department/` | `@<username>` |
| **R13** | S3: Frontend & UX | Faculty & Records Unit Console Eng. | Testimony Chukwuemeka | `frontend/src/features/faculty/`, `.../records/` | `@testimonycmk` |
| **R14** | S3: Frontend & UX | Notifications, Analytics & A11y Eng. | Edet Samuel Ntienseabasi | `frontend/src/features/analytics/`, `.../notifications/` | `@TRUCEPRETON` |
| **R15** | S4: Compliance, QA, DevOps & Research | NDPA 2023 / GAID (2025) & DSR Eng. | Bassey Edikan Henshaw | `backend/app/modules/dsr/`, `docs/compliance-ndpa/` | `@Bassey010` |
| **R16** | S4: Compliance, QA, DevOps & Research | Security & Pen-Testing Eng. | Adesite Solomon Adeolu | `tests/security/`, `SECURITY.md` | `@solomonadesite-spec` |
| **R17** | S4: Compliance, QA, DevOps & Research | Automated QA & Test Lead | Onu Obinna Vincent | `tests/e2e/`, `tests/load/`, `fixtures/` | `@obinna1-rgb` |
| **R18** | S4: Compliance, QA, DevOps & Research | Functional & Regression Testing Eng. | Goodness Solomon Anietie | `tests/backend/unit/` | `@Goodness381` |
| **R19** | S4: Compliance, QA, DevOps & Research | Fieldwork, Docs & UAT Eng. | Akpanusong Dorcas | `docs/fieldwork/`, `docs/diagrams/`, `docs/user-manuals/` | `@<username>` |

---

## 7. Contribution Workflow, Screenshots & Release History

### Development Methodology
UniRecord follows a hybrid **Design Thinking** (Week 1 discovery) to **Pod-Based Scrum-of-Scrums** and **GitHub Flow** lifecycle:
- **Branch naming:** `<type>/<role>-<issue#>-<slug>` (for example, `feat/R04-42-sla-timer`)
- **Commits:** Conventional Commits (for example, `feat(workflow): add 48h escalation check (#42)`)
- **Pull requests:** Direct pushes to `main` are blocked. Every PR requires linked issues, passing CI checks, peer/CODEOWNER review, zero PII/secrets, and completion of the Rule 13 AI disclosure checklist.

### Screenshots
Screenshots of the running application will be added to `docs/diagrams/exports/` and linked here as each sprint milestone is delivered.

### Release History
Releases follow Semantic Versioning (`v0.1.0-alpha` through `v1.0.0`) with **Completed**, **Known bugs and limitations**, and **How to run** sections in each GitHub Release.
- *Pending initial tagged release.*