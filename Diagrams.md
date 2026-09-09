# System Diagrams

This section contains the main design diagrams for **Rynok**. These diagrams describe the system architecture, functional behavior, software components, and database structure.

All diagrams below use Mermaid, which GitHub renders natively in wiki pages — no external image hosting needed, so they won't break or show up at the wrong size.

---

## Table of Contents

- [[Architecture Diagram](https://claude.ai/chat/e7f6d998-6106-4eb2-b429-0510edc8611c#architecture-diagram)](#architecture-diagram)
- [[Use Case Diagram](https://claude.ai/chat/e7f6d998-6106-4eb2-b429-0510edc8611c#use-case-diagram)](#use-case-diagram)
- [[Component Diagram](https://claude.ai/chat/e7f6d998-6106-4eb2-b429-0510edc8611c#component-diagram)](#component-diagram)
- [[Entity Relationship Diagram](https://claude.ai/chat/e7f6d998-6106-4eb2-b429-0510edc8611c#entity-relationship-diagram)](#entity-relationship-diagram)

---

# Architecture Diagram

The architecture diagram provides a high-level overview of the Rynok platform as currently implemented: how the Next.js frontend talks to the NestJS backend over REST, and how the backend persists data in PostgreSQL. The blockchain service and escrow smart contract are shown as **planned** (Milestone 3) — not yet integrated.

```mermaid
flowchart TB
    FE["Next.js<br/>frontend/"]
    API["NestJS API<br/>backend/src (auth, property)"]
    DB[("PostgreSQL<br/>TypeORM — users, properties")]
    BS["Blockchain Service<br/>planned — Milestone 3"]
    SC["Escrow Smart Contract<br/>Sepolia — planned"]

    FE -- "REST + JWT" --> API
    API --> DB
    API -. "planned" .-> BS
    BS -. "planned" .-> SC
```

---

# Use Case Diagram

The use case diagram represents the primary interactions between users and the platform. There is a single actor — **Usuario con wallet** — since Rynok does not assign separate buyer/seller/admin roles: the same connected wallet can publish a property and browse others. Purchasing and transaction history are shown as **planned** use cases, not yet implemented.

```mermaid
flowchart LR
    U(["Usuario con wallet"])
    UC1(["Conectar wallet<br/>MetaMask"])
    UC2(["Publicar propiedad"])
    UC3(["Editar / eliminar propiedad"])
    UC4(["Buscar y filtrar propiedades"])
    UC5(["Ver detalle de propiedad"])
    UC6(["Comprar propiedad<br/>planeado — Milestone 3"])
    UC7(["Ver historial de transacciones<br/>planeado — Milestone 4"])

    U --> UC1
    U --> UC2
    U --> UC3
    U --> UC4
    U --> UC5
    U -.-> UC6
    U -.-> UC7
```

---

# Component Diagram

The component diagram illustrates the software modules that make up Rynok today: the Next.js frontend (routes, components, wallet context, API client), the NestJS backend (`auth`, `property`, `user`), and PostgreSQL. The `contracts/` module (Solidity + Hardhat) is shown as **planned**, since blockchain integration hasn't started yet.

```mermaid
flowchart TB
    subgraph FE["frontend/ — Next.js"]
        FEAPP["app/ (rutas)"]
        FECOMP["components/"]
        FECTX["context/ (wallet)"]
        FELIB["lib/api.ts"]
    end

    subgraph BE["backend/src — NestJS"]
        AUTH["auth/"]
        PROP["property/"]
        USER["user/"]
    end

    DB[("PostgreSQL<br/>TypeORM")]

    subgraph SC["contracts/ — planned"]
        ESCROW["Escrow.sol (Hardhat)"]
    end

    FE -- "REST + JWT" --> BE
    AUTH --> DB
    PROP --> DB
    BE -. "planned" .-> SC
```

---

# Entity Relationship Diagram

The Entity Relationship Diagram (ERD) describes the database schema as currently implemented: `User` and `Property`, related by ownership. Authentication is wallet-signature based, so `User` has no password field. Entities from the original proposal that depend on Milestone 3/4 functionality — `Offer`, `Favorite`, multi-`Wallet` support, and `EscrowTransaction` — are **not implemented yet** and are called out below rather than shown as if they existed.

```mermaid
erDiagram
    USER ||--o{ PROPERTY : owns
    USER {
        uuid id PK
        string walletAddress "unique"
        string displayName "nullable"
        datetime createdAt
    }
    PROPERTY {
        uuid id PK
        string title
        text description
        string location
        decimal priceEth
        string imageUrl "nullable"
        uuid ownerId FK
        datetime createdAt
    }
```

> **Planned, not yet implemented:** `EscrowTransaction`, `Offer`, `Favorite`, and multi-wallet-per-user (`Wallet`) — these depend on the blockchain/escrow work scoped for Milestone 3 and the transaction history work scoped for Milestone 4.