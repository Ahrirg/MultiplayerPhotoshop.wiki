# Architecture Overview and Component Map

This page details the structural topology of the Multiplayer Among Us Photoshop ecosystem. The application relies on separated frontend rendering, an orchestration layer, persistent storage, and real-time state machines.

## Architectural Component Graph

This diagram illustrates the operational connections, protocols, and data flow between the four core systems.

```mermaid
graph TD
    %% Define Nodes
    subgraph Clientside
        FE[Frontend Client<br/>React]
    end

    subgraph Gamespace
        AS[Authority Server<br/>FastAPI Gateway]
        SS[Session Server<br/>Rust / Axum]
    end

    subgraph Persistence
        DB[Database Server<br/>FastAPI + SQLite]
    end

    %% Define Connections and Protocols
    FE -- "HTTP / REST (Game Config)" --> AS
    FE -- "WebSockets / REST (Live Updates)" --> SS

    AS -- "Internal HTTP / REST<br/>(Requires X-API-Token Header)" --> DB

    %% Component Roles
    style FE fill:#2d3748
    style AS fill:#1a365d
    style SS fill:#1c4532
    style DB fill:#744210
```

## Detailed Component Responsibilities

### Frontend
* **Maintainer:** ForRealScam
* **Core Responsibilities:**
  * Renders the multiplayer workspace canvas and processes user input metrics.
  * Masks game themes dynamically based on player role states distributed by the backend.
  * Manages active WebSocket connections to minimize connection drops during active gameplay.

### Authority Server
* **Maintainer:** Gustafas
* **Core Responsibilities:**
  * Serves as the centralized access manager and game rules validator.
  * Assigns player roles securely, preventing imposter metadata leaks to standard clients.
  * Validates game completion requests and routes authorized player metrics adjustments directly to storage handlers.

### Session Server
* **Maintainer:** Ahrirg
* **Core Responsibilities:**
  * Hosts live high-throughput memory channels via Tokio asynchronous tasks.
  * Coordinates real-time drawing actions across individual workspaces.
  * Executes graceful resource cleanups following game time expirations to maintain server stability.

### Database Server
* **Maintainer:** Gustafas
* **Core Responsibilities:**
  * Maintains integrity rules for users, win records, image assets, and session histories.
  * Isclaims public web access entirely; processes queries solely through validated local network proxy layers.