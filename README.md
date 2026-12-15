# CHTM Cooks

**Laboratory Equipment Management System** for the College of Hospitality and Tourism Management (CHTM), Gordon College.

CHTM Cooks handles the whole equipment borrowing process for the CHTM kitchen laboratories. Students browse the catalog and submit requests, instructors approve them, and custodians release and receive equipment by scanning QR codes. Every step is tracked, from the first request to the final return or replacement.

---

## Features

| Role | Capabilities |
| --- | --- |
| **Student** | Browse the equipment catalog, build a request cart, track request status, view borrowed items and due dates, show a personal QR code for pickup and return, and get help from the AI assistant |
| **Instructor** | Approve or decline class requests, view class borrowing statistics, check inventory, and export reports |
| **Custodian** | Prepare approved requests, scan QR codes at pickup and return, log walk-in transactions, inspect returned items, record damage and loss, and manage inventory |
| **Superadmin** | Manage users and class codes, view analytics, audit logs and activity history, import records, and configure inventory |

**Platform features**

- Real-time updates over server-sent events
- Installable Progressive Web App with offline support
- Encrypted traffic between the web app and the API (AES-256-GCM)
- JWT authentication with role-based access control
- Excel exports for inventory and borrowing reports
- Donation tracking with deeds of donation
- Replacement obligations for damaged or lost equipment
- Support tickets and student incident reports

---

## Architecture

```
┌────────────────────┐   encrypted    ┌────────────────────┐        ┌────────────┐
│  SvelteKit web app │ ─────────────▶ │  Laravel REST API  │ ─────▶ │  Database  │
│  (frontend/)       │   BFF proxy    │  (backend/)        │        └────────────┘
└────────────────────┘                └────────────────────┘
```

The SvelteKit app serves the interface and acts as a backend-for-frontend (BFF) proxy. It forwards encrypted requests to the Laravel API, which holds the business logic, data and real-time event streams.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | SvelteKit 2, Svelte 5, TypeScript, Tailwind CSS 4, Vite, Vite PWA, Dexie (IndexedDB) |
| **Backend** | Laravel 12, PHP 8.2, Laravel Sanctum, JWT |
| **Data** | PostgreSQL / MySQL (production), SQLite (local development), Redis |
| **Services** | Google Gemini (AI assistant), Cloudinary (image storage), SMTP mail |
| **Tooling** | ZXing and html5-qrcode (QR scanning), ExcelJS, Docker, Nginx, Supervisor |

---

## Repository Structure

```
chtmcooks/
├── frontend/    SvelteKit web application (UI and BFF proxy)
└── backend/     Laravel REST API (business logic, database, real-time)
```

---

## Getting Started

### Prerequisites

- Node.js 20 or later
- PHP 8.2 or later and Composer
- A database supported by Laravel (SQLite works for local development)

### 1. Backend

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

The API runs at `http://127.0.0.1:8000`.

### 2. Frontend

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

The web app runs at `http://localhost:5173`.

### Environment Variables

Each app has its own `.env.example`. These variables connect the two apps:

| Variable | Where | Purpose |
| --- | --- | --- |
| `LARAVEL_API_URL` | frontend | Address of the Laravel API |
| `API_ENCRYPTION_KEY` | frontend and backend | Shared base64 AES-256 key for encrypted requests (must be identical in both `.env` files) |
| `FRONTEND_URL` | backend | Address of the web app, used in email links |

---

## Deployment

- **Backend:** ships as a Docker image (`backend/Dockerfile`) running Nginx, PHP-FPM and Supervisor. The container runs migrations on startup.
- **Frontend:** builds with `npm run build` and deploys to any platform supported by the SvelteKit adapters.

---

## Documentation

The system design documents, including the context diagram, data flow diagrams, flowcharts and system architecture, are in [`frontend/docs`](frontend/docs).

---

<p align="center">Developed for the College of Hospitality and Tourism Management, Gordon College.</p>
