# Repository Home and Wiki Index

Welcome to the Among Us Multiplayer Photoshop project wiki. This platform handles the coordination, architecture, and deployment procedures for our multiplayer canvas deduction game.

## Structural Overview

The application architecture contains four interconnected components managed across distinct technical stacks:

1. **Frontend:** React application presentation engine.
2. **Authority Server:** Central validation and gateway controller.
3. **Database Server:** Data persistence engine utilizing FastAPI and SQLite.
4. **Session Server:** Real-time state coordination engine powered by Rust and Axum.

## Wiki Navigation Directory

Use the directory below to navigate through the architectural blueprints, payload models, and maintenance workflows:

* **[Testing Matrix](Testing-Matrix):** Integration mapping, procedural system setups, expected endpoint outcomes, and validation test paths.
* **[Architecture Map](Architecture-Map):** Operational structural boundaries, structural flow diagrams, and internal messaging paths.
* **[Component Maintenance Guide](Component-Maintenance-Guide):** Installation instructions, dependency syncing tools, and service startup operations for all stacks.
* **[Data Layer Schema Reference](Data-Layer-Schema-Reference):** Complete API payload data structure definitions, data management rules, and structural type specifications.

## Core Component Maintainers

For domain-specific questions, reference updates, or structural review procedures, connect directly with the designated service owner:

* **Frontend Client UI:** ForRealScam
* **Authority Gateways:** Gustafas
* **Real-time Session Engines:** Ahrirg

## Development Environment Setup Sequence

To spin up a complete sandbox environment locally, initialize the components sequentially using the deployment models described in the guide:

1. Build the localized database layer storage targets.
2. Spin up the authority boundary controllers.
3. Launch the Axum-backed real-time state listeners.
4. Bind the client-side frontend dev platform.