# 1. Global Prerequisites and Toolchains

To build and maintain this multi-language project, install the following environments on your workstation:

* **Node.js** — Version `18.x` or higher *(Frontend layer)*
* **Rust Toolchain** — Stable channel with Cargo and Tokio *(Session Server layer)*
* **Python** — Version `3.13+` managed through `uv` *(Database + Authority layers)*

---

# 2. Frontend Core Configuration

* **System Maintainer:** ForRealScam
* **Technology Stack:** React / Next.js

The frontend layer handles:

* Drawing canvas rendering
* Local vector updates
* Player coordinate synchronization
* Secret keyword blocking when an imposter profile is active

## Dependency Installation

Run the following command inside the frontend root directory:

```
npm install
```

---

## Local Development Environment

Start the hot-reload development server:

```
npm run dev
```

This automatically rebuilds UI changes and refreshes connected browser sessions.

---

## Production Build Compilation

Generate optimized production-ready assets:

```
npm run build
```

This process tree-shakes unused modules and prepares the static distribution bundle.

---

# 3. Session Server Infrastructure

* **System Maintainer:** Ahrirg
* **Technology Stack:** Rust / Axum / Tokio / WebSockets

The Session Server manages all high-speed transient game state including:

* Live mouse coordinate propagation
* Real-time chat routing
* Instant canvas pixel synchronization

This layer intentionally avoids persistent storage operations.

---

## Run Local Session Engine

Compile and launch the Axum service using default runtime ports:

```
cargo run
```

---

## Production Binary Build

Compile the optimized release binary:

```
cargo build --release
```

This strips debug references and maximizes runtime throughput.

---

# 4. Database Server Ecosystem

* **System Maintainer:** Gustafas
* **Technology Stack:** FastAPI / Uvicorn / SQLite

The Database Server manages:

* Persistent user entities
* Match history storage
* Victory tracking
* Canvas metadata persistence

---

## Package Synchronization

Install and lock dependencies using the `uv` package manager:

```
uv sync
```

---

## Local Development Gateway

Launch the FastAPI application with automatic reload support:

```
uv run fastapi dev main.py
```

---

## Alternative Production Execution

Run the application directly through Uvicorn:

```
uv run uvicorn app.main:app --reload
```

---

# 5. Security Tokens and Environment Variables

The application relies on internal verification tokens for secure communication between services.

Create a file named `.env` inside both:

* Database Server deployment directory
* Authority Server deployment directory

---

## Environment Configuration

```

# SQLite database target

DATABASE_URL=sqlite:///./data/app.db

# Uploaded file storage directory

DATA_DIR=./data

# Internal service authentication token

INTERNAL_API_TOKEN=your-configured-secure-token
```

---

# Security Guidelines for Developers

## Token Null Mode

Leaving `INTERNAL_API_TOKEN` empty enables developer mode and bypasses endpoint verification.

* Safe for local development only
* Never deploy publicly with an empty token

---

## Proxy Access Rule

The Database Server must never be publicly exposed.

All mutations and historical record updates must pass through the Authority Server proxy layer using the secure request header:

PLACEHOLDER
X-API-Token
PLACEHOLDER
