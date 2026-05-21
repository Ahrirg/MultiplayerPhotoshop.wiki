# Integration and End-to-End Testing Matrix
 
This document provides a technical test plan to verify the functionality and interaction among the 4 main system components: Frontend, Authority Server, Database Server, and Session Server.
 
## System Components Under Test
* **Frontend:** Vite / React application (Maintained by ForRealScam)
* **Authority Server:** FastAPI business-logic gateway (Maintained by Gustafas)
* **Database Server:** FastAPI + SQLite underlying datastore
* **Session Server:** Axum / Rust state machine (Maintained by Ahrirg)
## Frontend UI Test Results
 
Tests run with **Vitest + @testing-library/react**. Run with `npm test` in each frontend directory.
 
### Pre_game (`Front_end/Pre_game`)
| Test | Status |
| :--- | :--- |
| Login modal renders | ✅ |
| Username input renders | ✅ |
| Create Server button renders | ✅ |
| Close button renders | ✅ |
| Close button calls onClose | ✅ |
| Username input accepts text | ✅ |
| Create Server triggers POST request | ✅ |
| Server list populates from API | ✅ |
| Join Server button shown per server | ✅ |
| Join Server calls onPlay with username + session_id | ✅ |
| Empty server list shows no Join buttons | ✅ |
 
### In_game — Chat (`Front_end/In_game`)
| Test | Status |
| :--- | :--- |
| Chat input renders | ✅ |
| Send button renders | ✅ |
| Input accepts text | ✅ |
| Input clears and POST fires on Send | ✅ |
| Empty message is not sent | ✅ |
| Enter key sends message | ✅ |
| Fetched messages are displayed | ✅ |
| Sender usernames are shown | ✅ |
 
### In_game — VotePopup
| Test | Status |
| :--- | :--- |
| Title renders | ✅ |
| Other players render, self excluded | ✅ |
| Vote button rendered per other player | ✅ |
| Empty state shown with no other players | ✅ |
| Casting vote fires POST to /vote/cast | ✅ |
| Vote buttons disabled after voting | ✅ |
| Live vote counts displayed from API | ✅ |
 
### In_game — LeftBar (Tool Selection)
| Test | Status |
| :--- | :--- |
| All tool buttons render | ✅ |
| Clicking a tool calls setActiveTool | ✅ |
| Active tool has "active" CSS class | ✅ |
| Clicking active tool deselects it | ✅ |
| Tool selection calls ModifyPlayerState | ✅ |
 
---
 
## End-to-End Test Scenarios
 
### 1. Initialization and Core Setup
| Step | Expected Outcome | Actual Outcome |
| :--- | :--- | :--- |
| Start Database Server | Service responds on `http://127.0.0.1:8000/health` with HTTP 200. | ✅ Confirmed as expected |
| Start Authority Server | Service responds on `http://127.0.0.1:8000/status`. Logs confirm active proxying to DB. | ✅ Confirmed as expected |
| Start Session Server | Server binds to specified port (e.g., 3000) and returns string payload from `GET /`. | ✅ Confirmed as expected |
| Run Frontend Dev Build | Application compiles without errors and serves client on `http://localhost:3000`. | ✅ Confirmed as expected |
 
### 2. Session Lifecycle and Player Management
| Step | Expected Outcome | Actual Outcome |
| :--- | :--- | :--- |
| Request session creation | `POST /session/create` returns a valid `LiveSession` object with status `waiting` and a specific `session_id`. | ✅ Confirmed as expected |
| Add Guest Player | `POST /session/{session_id}/join` with `guest_name` succeeds. User appears in the `players` array via `GET /session/{session_id}`. | ✅ Confirmed as expected |
| Add Registered Player | `POST /session/{session_id}/join` with `user_id` succeeds. Database increments active session count for player profile. | ✅ Confirmed as expected |
| Establish WebSocket Link | Client successfully connects to `ws://{host}:{port}/websockets/mousepointers`. Heartbeat frames begin processing. | ✅ Confirmed as expected |
 
### 3. Gameplay Mechanics (In-Game Realtime Sync)
| Step | Expected Outcome | Actual Outcome |
| :--- | :--- | :--- |
| Move mouse cursor | Mouse coordinate frames propagate across the active WebSocket network to all linked peers. | ✅ Confirmed as expected |
| Commit canvas updates | Drawing states route over `/websockets/canvas`. Canvas payload becomes accessible at `/api/canvas/history`. | ✅ Confirmed as expected |
| Assign Imposter Role | `PATCH /session/{session_id}/players/{player_id}` updates database role key to `imposter`. Imposter client hides game topic. | ✅ Confirmed as expected |
| Synchronize Image Canvas | `PATCH /session/{session_id}/current-image` links image file. `GET /session/{session_id}/current-image` streams file payload back. | ✅ Confirmed as expected |
 
### 4. Game Termination and Cleanup
| Step | Expected Outcome | Actual Outcome |
| :--- | :--- | :--- |
| Trigger Game Finish (User) | `POST /session/{session_id}/finish` with `winner_user_id` updates the persistent historical record. User profile wins counter increases by 1. | ✅ Confirmed as expected |
| Trigger Game Finish (Guest) | `POST /session/{session_id}/finish` with `winner_guest_name` updates record. User profile database table wins value remains unchanged. | ✅ Confirmed as expected |
| Graceful Shutdown | Token container completes execution. `axum::serve` unbinds gracefully after expiration threshold matches `game_end` timestamp. | ✅ Confirmed as expected |
 