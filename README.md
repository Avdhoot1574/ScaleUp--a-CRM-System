# ScaleUp — Customer Relationship Management System

ScaleUp is a full-stack Customer Relationship Management (CRM) application designed to streamline customer relationships, sales operations, lead management, and business workflows through a centralized digital workspace.

Built using FastAPI, PostgreSQL, and React, the application features a modular backend architecture, role-based access control, RESTful APIs, asynchronous database operations, and an interactive business dashboard.

## Key Features

- **Business Dashboard** — Monitor sales pipeline value, qualified leads, customer contacts, won/lost deals, and pending tasks.
- **Lead Management** — Manage potential customers, lead sources, priorities, statuses, and sales assignments.
- **Lead-to-Deal Conversion** — Convert leads into sales opportunities while maintaining associated customer records.
- **Sales Pipeline Management** — Track deal stages, monetary values, closing probabilities, and expected closing dates.
- **Company & Contact Management** — Maintain centralized business and customer information.
- **Activity Management** — Record customer calls, emails, meetings, notes, and follow-ups.
- **Task Management** — Assign tasks, manage priorities, track deadlines, and monitor completion status.
- **Authentication** — JWT-based access tokens with Argon2 password hashing.
- **Role-Based Access Control (RBAC)** — Administrator and Sales Representative roles with permission-based access.
- **Search, Filtering & Pagination** — Efficiently navigate and manage CRM records.
- **Responsive Interface** — React-based dashboard with desktop and mobile navigation.
- **Containerization** — Docker and Docker Compose support for backend and database deployment.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, JavaScript, CSS, Vite |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy Async |
| Database Driver | asyncpg |
| Database Migrations | Alembic |
| Data Validation | Pydantic |
| Authentication | JWT, Argon2, RBAC |
| API Integration | REST API, Axios |
| Routing | React Router |
| DevOps | Docker, Docker Compose |
| API Documentation | Swagger UI, ReDoc |

## System Architecture

```mermaid
flowchart TD
    A[React Frontend] --> B[REST API - FastAPI]
    B --> C[Authentication and RBAC]
    C --> D[API Routes]
    D --> E[Pydantic Validation]
    E --> F[Business Logic and Services]
    F --> G[CRUD Operations]
    G --> H[SQLAlchemy Async ORM]
    H --> I[(PostgreSQL Database)]
```

The backend follows a modular monolithic architecture with separation of API routing, business logic, data validation, database models, and persistence operations.

## CRM Workflow

```mermaid
flowchart LR
    A[Company] --> B[Contact]
    B --> C[Lead]
    C --> D[Deal Conversion]
    D --> E[Sales Pipeline]
    E --> F[Won or Lost]
    C --> G[Tasks and Activities]
    D --> G
```

## Database Design

The relational database manages interconnected CRM entities:

- Users
- Companies
- Contacts
- Leads
- Deals
- Activities
- Tasks
- Audit Logs

Database schema versioning and migrations are managed using Alembic.

## Project Structure

```text
ScaleUp--a-CRM-System/
├── crm_backend/
│   ├── app/
│   │   ├── api/routes/
│   │   ├── crud/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── config.py
│   │   ├── database.py
│   │   └── main.py
│   ├── alembic/
│   ├── requirements.txt
│   ├── Dockerfile
│   └── docker-compose.yml
│
└── crm_frontend/
    ├── src/
    │   ├── components/
    │   ├── context/
    │   ├── lib/
    │   ├── pages/
    │   └── App.jsx
    ├── package.json
    └── vite.config.js
```

## API Endpoints

| Endpoint | Description |
|---|---|
| `/api/v1/auth` | Registration and authentication |
| `/api/v1/users` | User and role management |
| `/api/v1/companies` | Company management |
| `/api/v1/contacts` | Customer contact management |
| `/api/v1/leads` | Lead management and conversion |
| `/api/v1/deals` | Sales opportunity management |
| `/api/v1/activities` | Customer interaction tracking |
| `/api/v1/tasks` | Task management |
| `/api/v1/dashboard` | Business analytics |

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/Avdhoot1574/ScaleUp--a-CRM-System.git
cd ScaleUp--a-CRM-System
```

### Backend Setup

```bash
cd crm_backend
python -m venv .venv
```

Activate the virtual environment and install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file using `.env.example`, configure the PostgreSQL connection and JWT secret, and then run:

```bash
alembic upgrade head
uvicorn app.main:app --reload
```

### Frontend Setup

```bash
cd crm_frontend
npm install
```

Configure the frontend `.env` file:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000/api/v1
```

Start the development server:

```bash
npm run dev
```

### Local URLs

- Frontend: http://localhost:5173
- Backend: http://localhost:8000
- Swagger API Documentation: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## Project Objective

ScaleUp demonstrates the practical implementation of enterprise business workflows, relational database design, asynchronous backend development, role-based authorization, and full-stack application architecture.

## Author

**Avdhoot Nakod**

Computer Science Graduate | Full-Stack Developer

[GitHub Profile](https://github.com/Avdhoot1574)
