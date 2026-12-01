# Senzar — Trazabilidad Agroindustrial para Exportaciones Peruanas

![Status](https://img.shields.io/badge/Status-Interactive_Prototype-blue)
![Tech](https://img.shields.io/badge/Implemented-React_19_|_Vite_6_|_TypeScript-2D5A27)
![Market](https://img.shields.io/badge/Focus-Peru_Agroexport_2026-6f9b69)

> **ARKELYTHEX Ecosystem** — Formerly known as **EdgeTraz Agro**, **Senzar** is part of the [ARKELYTHEX](https://github.com/arkelythex) venture studio.

**Senzar** is an agro-industrial traceability platform designed for Peruvian export chains (mango, table grape, blueberry, avocado, coffee, and cocoa) operating in rural areas with intermittent connectivity.

## Current State (What Is Implemented Today)

This repository currently ships the **interactive frontend prototype** built with **React 19, TypeScript 5.8, Vite 6, and Tailwind CSS**, using synthetic demo data (`Fundo San José — Campaña 2026`, Piura) to validate field-to-port traceability workflows across six operational screens:

- **Dashboard**: Campaign KPIs, interactive 9-lot field heatmap (`Mango Kent`, `Uva Red Globe`, `Mango Edward`), and a live chain-of-custody inspector from harvest to quality check.
- **Smart Entry**: Fullscreen 3-step phytosanitary wizard (`Identificación → Actividad → Evidencia`) designed for offline field capture, dosage control, and PPE/machinery safety verification.
- **Pre-Export Audit (`Auditoría`)**: Lot compliance queue against SENASA requirements, missing-evidence alerts, and an inline VUCE technical report preview.
- **Cold-Chain Logistics (`Logística`)**: Fleet tracking (`Fundo San José → Puerto Paita`), temperature telemetry indicators, and arrival estimates.
- **SENASA / VUCE Reports (`Reportes SENASA`)**: Export document templates (phytosanitary certificate, certificate of origin, inspection report) and submission history.
- **Settings (`Configuración`)**: Farm profile, SENASA registration code, and offline sync preferences.

> **Scope note**: No backend, database, Rust edge gateway, or AI/ML inference runs in this repository yet. Those components belong to the target architecture documented under [`docs/`](./docs/).

## 2025–2026 Market & Regulatory Context

Peruvian agro-exports closed **2025 at a historic record of US$ 15,013 million** (MIDAGRI / ADEX), with 2026 projections holding near **US$ 14,900–15,000 million** despite northern coastal climate variability affecting mango volumes. Exporters now face converging international traceability requirements:

- **EU Deforestation Regulation (EUDR — Regulation (EU) 2023/1115)**: Applies **December 30, 2026** for medium and large operators (and **June 30, 2027** for SMEs), requiring exact plot geolocation polygons and Due Diligence Statements for covered commodities such as coffee, cocoa, wood, and oil palm.
- **US FDA FSMA Rule 204**: Federal enforcement was extended 30 months to **July 20, 2028**, while major US retail buyers already require earlier lot-level Critical Tracking Events (CTEs) and Key Data Elements (KDEs) across fresh produce supply chains.
- **SENASA / VUCE & GlobalG.A.P.**: Ongoing phytosanitary, residue, and chain-of-custody auditability from northern packing houses to ports such as Paita.

## Running Locally

### Requirements

- [Bun](https://bun.sh/) `1.4+` (or Node.js `22+`)

### Commands

```bash
bun install --frozen-lockfile
bun run dev
```

To typecheck and build for production:

```bash
bun run tsc --noEmit
bun run build
```

## Repository Structure

```text
.
├── App.tsx                 # Top-level screen router
├── components/             # Shared Header, Sidebar, and Icon primitives
├── screens/                # 6 operational prototype screens (synthetic demo data)
├── docs/                   # Target architecture, functional spec, and edge-case matrix
│   ├── SPEC-001-Core.md
│   ├── Architecture.md
│   └── Edge-Cases.md
├── index.html              # Vite entry document
├── package.json            # React 19 + Vite 6 + TypeScript config
└── vite.config.ts
```

## Planned Target Architecture (Roadmap)

The long-term engineering roadmap documented in [`docs/Architecture.md`](./docs/Architecture.md) and [`docs/SPEC-001-Core.md`](./docs/SPEC-001-Core.md) covers:

1. **Offline-First Field Persistence**: Local SQLite/IndexedDB event queue with idempotent sync and conflict resolution for zero-connectivity farms.
2. **Edge Gateway & Telemetry**: Rust-based edge collector for cold-chain sensors and plot-level GPS/polygon capture (EUDR / FSMA 204 KDEs).
3. **Verifiable Export Ledger**: Signed custody events and automated SENASA / VUCE export dossiers.

---

## ARKELYTHEX Ecosystem

| Component | Description |
|-----------|-------------|
| [ARKELYTHEX](https://github.com/arkelythex) | Engineering venture studio |
| [Senzar](https://github.com/arkelythex/senzar) | Agro-industrial export traceability |
| [Estado (CivicTech Peru)](https://github.com/arkelythex/estado) | Civic tech for Peruvian public digital services |
| [elect-validate](https://github.com/arkelythex/elect-validate) | Electoral act validation suite |
| [Drenyra GPUI](https://github.com/arkelythex/drenyra-gpui) | Fiscal intelligence host |
