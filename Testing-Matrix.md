# Integration and End-to-End Testing Matrix

This document provides a technical test plan to verify the functionality and interaction among the 4 main system components: Frontend, Authority Server, Database Server, and Session Server.

## System Components Under Test
* **Frontend:** Next.js / React application (Maintained by ForRealScam)
* **Authority Server:** FastAPI business-logic gateway (Maintained by Gustafas)
* **Database Server:** FastAPI + SQLite underlying datastore
* **Session Server:** Axum / Rust state machine (Maintained by Ahrirg)

---

# End-to-End Test Scenarios

## 1. Initialization and Core Setup

| Status | Action / Step | Components Involved | Verification Method / Expected Outcome |
| :---: | :--- | :--- | :--- |
| ☐ | Start Database Server | Database Server | Service responds on `http://127.0.0.1:8000/health` with HTTP 200. |
| ☐ | Start Authority Server | Authority Server, DB | Service responds on `http://127.0.0.1:8000/status`. Logs confirm active proxying to DB. |
| ☐ | Start Session Server | Session Server | Server binds to specified port (e.g., `3000`) and returns string payload from `GET /`. |
| ☐ | Run Frontend Dev Build | Frontend | Application compiles without errors and serves client on `http://localhost:3000`. |

---

## 2. Session Lifecycle and Player Management

| Status | Action / Step | Components Involved | Verification Method / Expected Outcome |
| :---: | :--- | :--- | :--- |
| ☐ | Request session creation | Frontend → Authority → DB | `POST /session/create` returns a valid `LiveSession` object with status `waiting` and a specific `session_id`. |
| ☐ | Add Guest Player | Frontend → Authority → DB | `POST /session/{session_id}/join` with `guest_name` succeeds. User appears in the `players` array via `GET /session/{session_id}`. |
| ☐ | Add Registered Player | Frontend → Authority → DB | `POST /session/{session_id}/join` with `user_id` succeeds. Database increments active session count for player profile. |
| ☐ | Establish WebSocket Link | Frontend → Session Server | Client successfully connects to `ws://{host}:{port}/websockets/mousepointers`. Heartbeat frames begin processing. |

---

## 3. Gameplay Mechanics (In-Game Realtime Sync)

| Status | Action / Step | Components Involved | Verification Method / Expected Outcome |
| :---: | :--- | :--- | :--- |
| ☐ | Move mouse cursor | Frontend → Session Server | Mouse coordinate frames propagate across the active WebSocket network to all linked peers. |
| ☐ | Commit canvas updates | Frontend → Session Server | Drawing states route over `/websockets/canvas`. Canvas payload becomes accessible at `/api/canvas/history`. |
| ☐ | Assign Imposter Role | Authority → DB | `PATCH /session/{session_id}/players/{player_id}` updates database role key to `imposter`. Imposter client hides game topic. |
| ☐ | Synchronize Image Canvas | Authority → DB | `PATCH /session/{session_id}/current-image` links image file. `GET /session/{session_id}/current-image` streams file payload back. |

---

## 4. Game Termination and Cleanup

| Status | Action / Step | Components Involved | Verification Method / Expected Outcome |
| :---: | :--- | :--- | :--- |
| ☐ | Trigger Game Finish (User) | Authority → DB | `POST /session/{session_id}/finish` with `winner_user_id` updates the persistent historical record. User profile wins counter increases by 1. |
| ☐ | Trigger Game Finish (Guest) | Authority → DB | `POST /session/{session_id}/finish` with `winner_guest_name` updates record. User profile database table wins value remains unchanged. |
| ☐ | Graceful Shutdown | Session Server | Token container completes execution. `axum::serve` unbinds gracefully after expiration threshold matches `game_end` timestamp. |

---

# Notes

- Mark completed tests with `☑`.
- Keep logs from all services available during execution for easier debugging.
- Recommended execution order:
  1. Database Server
  2. Authority Server
  3. Session Server
  4. Frontend
- Prefer isolated test sessions for repeatable verification.