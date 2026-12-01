# 6ID Distributed Ecosystem

**Status:** Corporate / Private (6ID Trading Solutions)
**Role:** Freelance engineer, later co-founder of [TessTrade](https://github.com/samuelmonteirotf/TessTrade) with the client
*Source code withheld under corporate security policies.*

The 6ID ecosystem is a distributed infrastructure designed to manage licenses, authenticate users, and process administration tasks for trading platforms. It consists of a centralized API backend, a web management console, and a native Windows desktop client.

## Core Architecture & Components

* **API Backend (Python):** Built with FastAPI and SQLAlchemy for asynchronous, high-throughput REST endpoints. It manages user identities, license validation, and generates PDF reports programmatically.
* **Web Management Console (React/Next.js):** A server-side rendered application utilizing Next.js 14 App Router. It serves as the primary dashboard for license administration, built with Tailwind CSS and Radix UI primitives.
* **Native Desktop Client (C#/.NET 8 WPF):** The "6ID Multi-License Manager" runs directly on user machines. It implements the MVVM pattern and uses advanced .NET 8 Ahead-of-Time (AOT) and ReadyToRun compilation to deliver a highly optimized, single-file binary with minimal memory footprint.

## System Topology

```mermaid
graph TD
    WebClient([Web Console: Next.js / React 18])
    DesktopClient([Desktop Client: WPF / .NET 8])
    Proxy[API Gateway / Load Balancer]
    FastAPI[Core API: Python / FastAPI]
    DB[(PostgreSQL / AsyncPG)]
    PDFService[Report Generator: ReportLab]
    
    WebClient -->|HTTPS| Proxy
    DesktopClient -->|HTTPS / REST| Proxy
    Proxy --> FastAPI
    FastAPI -->|Async Read/Write| DB
    FastAPI -->|Generate| PDFService
```

## Technology Stack

* **Backend Services:** Python, FastAPI, Uvicorn/Gunicorn, Alembic
* **Frontend Web:** Next.js 14, React 18, TypeScript, Tailwind CSS
* **Desktop Client:** C#, .NET 8.0 Windows, WPF, MVVM
* **Database Layer:** PostgreSQL, SQLAlchemy, Asyncpg
* **UI Components:** Shadcn UI, Recharts, Radix UI
* **Security & Auth:** JWT (python-jose), bcrypt, Zod (validation)
* **Infrastructure:** Docker, Docker Compose, Shell Scripting

## Technical Implementations

**Asynchronous Data Layer**
The backend utilizes FastAPI combined with Asyncpg and SQLAlchemy 2.0 to handle concurrent license validation requests from desktop clients, preventing thread blocking during I/O operations.

**Optimized Desktop Runtime**
The Windows client is compiled using aggressive .NET 8 optimization flags (`PublishReadyToRun`, `TieredPGO`, `ServerGarbageCollection=false`). This produces a standalone, self-contained executable that minimizes cold start time and reduces the memory overhead typical of standard WPF applications.

**Unified Type Validation**
While the backend validates incoming payloads strictly using Pydantic, the Next.js frontend mirrors this validation on the client edge using Zod and React Hook Form. This ensures data integrity before network transmission and eliminates malformed requests hitting the API proxy.

**Incident Response and Hardening**
After an attack on the production server, I led the response and hardened the stack: authenticated payment webhooks, database and API ports closed to the internet, and public traffic moved behind a Cloudflare Tunnel with SSH, HTTP and HTTPS closed on both IPv4 and IPv6.
