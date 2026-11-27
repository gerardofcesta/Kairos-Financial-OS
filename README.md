# KAIROS (v1 Alpha Archive) — Evolution to Kairos Financial HS

[![Status](https://img.shields.io/badge/Status-Historical%20Alpha%20Archive-64748b)](#architectural-evolution-v1-alpha--v9-production)
[![Successor](https://img.shields.io/badge/New%20GitHub%20Architecture-Kairos--HS-10b981)](https://github.com/gerardofrancescocesta-bot/Kairos-HS)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-K--HS%20%2F%2F%20Human%20System-0ea5e9)](https://github.com/gerardofrancescocesta-bot/K-Human-System)
[![Live Platform](https://img.shields.io/badge/Live%20Public%20Beta-kairos.khuman.app-f59e0b)](https://kairos.khuman.app)

> **Repository Transition Notice**
>
> This repository preserves the historical milestone of **KAIROS v1 (Alpha)**—the initial proof-of-concept developed years ago to explore deterministic personal ERP modeling, net-worth tracking, and cashflow forecasting.
>
> Over multiple years of continuous R&D, quantitative engineering, and adversarial security hardening, that early Alpha prototype has transformed into **Kairos Financial HS**, one of the two core production platforms of the **[K-HS // Human System](https://khuman.app)** ecosystem.
>
> - **Explore the Technical Architecture of the New Kairos:** [**`github.com/gerardofrancescocesta-bot/Kairos-HS`**](https://github.com/gerardofrancescocesta-bot/Kairos-HS)
> - **Explore the Unified K-HS Ecosystem Architecture:** [**`github.com/gerardofrancescocesta-bot/K-Human-System`**](https://github.com/gerardofrancescocesta-bot/K-Human-System)
> - **Access the Live Web Platform (Open Test Phase):** [**`https://kairos.khuman.app`**](https://kairos.khuman.app) · Portal: [**`https://khuman.app`**](https://khuman.app)

---

## Why the Legacy v1 Source Tree Was Sunset

The original v1 codebase in this repository consisted of a single-user Python/Streamlit prototype backed by a flat 10-table local SQLite schema. While it validated the core thesis—treating personal wealth with the rigor of an enterprise financial operating system—real-world testing exposed fundamental architectural limits that required a clean-slate rewrite:

1. **Monolithic UI-State Coupling -> Decoupled FastAPI + Zero-Sourcemap React/TypeScript SPA:**
   Streamlit's full-script rerun model prevented sub-100ms interactive simulations, strict Content-Security-Policy headers, and responsive multi-device layouts (`375px` mobile companion vs. `1440px` desktop workstation).
2. **Basic Local Storage -> Dual-Slot Cryptographic Vault & Multi-Tenant Isolation:**
   The commercial-grade evolution introduced `Argon2id` password hashing, strict CSRF/Origin enforcement, `AES-256-GCM` Dual-Slot Vault encryption (OS Keyring + 24-word mnemonic recovery), and full GDPR Art. 17/20 portability and erasure.
3. **Simple Linear Projections -> Quantitative Capital Allocation Engines:**
   What started as basic income/expense projection evolved into **SML/APT multi-factor portfolio diagnostics**, **FIRE 2.0 sequence-of-returns modeling**, **TAN/TAEG mortgage & debt-service feasibility**, **Auto TCO 2.0** (Purchase vs. Balloon vs. Leasing vs. Long-Term Rental with opportunity cost of capital), and **Real Net Spendable liquidity** net of Italian F24/INPS tax reserves.

Because **Kairos Financial HS** is now an active commercial-track platform within **K-HS // Human System** (currently open in public beta prior to commercial licensing), proprietary application source code is maintained in private repositories, while full system specifications, mathematical models, and security architectures are documented publicly in **[`Kairos-HS`](https://github.com/gerardofrancescocesta-bot/Kairos-HS)**.

---

## Architectural Evolution (`v1 Alpha` -> `v9 Production`)

```mermaid
flowchart LR
    subgraph V1["Phase 1 — Historical Alpha (This Archive)"]
        A1["Single-User Streamlit Script"]
        A2["Flat 10-Table Local SQLite"]
        A3["Basic Cashflow & Static PDF Export"]
    end

    subgraph RD["Phase 2 — Multi-Year R&D & Refactoring"]
        B1["Alembic Schema Migrations & Strict Domain Models"]
        B2["SHA-256 Bank Importer & Italian Tax/F24 Engine"]
        B3["SML/APT Quant Lab, Auto TCO 2.0 & FIRE 2.0"]
    end

    subgraph V9["Phase 3 — Kairos Financial HS (Live Production)"]
        C1["FastAPI + React 18 SPA + Mobile Viewer"]
        C2["Argon2id + Dual-Slot AES-256-GCM + OWASP ASVS L2"]
        C3["Hardened Docker (cap_drop ALL) behind Caddy TLS 1.3"]
    end

    V1 --> RD --> V9
```

---

## Continue to the Current Project

| Destination | Purpose | Link |
| :--- | :--- | :--- |
| **Kairos-HS (GitHub)** | Deep-dive technical specification, quantitative models, security architecture & diagrams | [`github.com/gerardofrancescocesta-bot/Kairos-HS`](https://github.com/gerardofrancescocesta-bot/Kairos-HS) |
| **K-Human-System (GitHub)** | Infrastructure topology, Caddy/Docker hardening & Zero-Knowledge `K // Ops` telemetry | [`github.com/gerardofrancescocesta-bot/K-Human-System`](https://github.com/gerardofrancescocesta-bot/K-Human-System) |
| **Kairos Live WebApp** | Try the live platform during the open testing phase | [`https://kairos.khuman.app`](https://kairos.khuman.app) |
| **K-HS Unified Portal** | Overview of the **Kairos** + **Klastos** Human System | [`https://khuman.app`](https://khuman.app) |
