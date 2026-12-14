<div align="center">

# Breno Mattos Vilela

**Senior Full-Stack Engineer · Software Architect · Systems & DevSecOps**

*Designing, building, and operating mission-critical enterprise ecosystems end-to-end — from custom OIDC Identity Providers and native Go Windows agents to real-time financial and logistics platforms.*

<p>
  <a href="https://www.linkedin.com/in/breno-mattos-vilela">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="README.pt-BR.md">
    <img src="https://img.shields.io/badge/Idioma-Ler_em_Português_(BR)-00965E?style=for-the-badge" alt="Ler em Português" />
  </a>
  <img src="https://img.shields.io/badge/Open_to_Work-Remote_(Brazil_%26_Global)-0E2E9B?style=for-the-badge" alt="Open to Remote Work" />
</p>

<sub>
  📍 <strong>Brazil · Remote (UTC-3)</strong> &nbsp;|&nbsp;
  🗣️ <strong>Languages:</strong> Portuguese (Native) · English (Intermediate) · Spanish (Intermediate)
</sub>

</div>

---

## Executive Summary

I am a **Senior Full-Stack Engineer** specializing in **TypeScript, Node.js, Next.js, React, SQL, and Go**, with hands-on ownership across the full software lifecycle — architecture, backend engineering, frontend UX, security hardening, and production operations.

I architected and shipped an **integrated corporate ecosystem of 10+ production applications** covering Federated Identity (custom OIDC IdP), Remote IT Monitoring & Management (RMM with a native Go agent), Real-Time Treasury, SLA Workflows, Legal Intelligence, and High-Volume Logistics (WMS & Fleet).

- **Full-Stack & Systems Ownership:** Comfortable moving from React/Next.js UI architecture down to Node.js/Fastify/Express APIs, SQL query tuning, WebSockets, Redis Pub/Sub, and native Go Windows services.
- **Security & Compliance by Design:** Built a custom **OIDC Identity Provider (`RS256/JWKS` + PKCE)**, **FIDO2/WebAuthn Passkeys**, tamper-evident **SHA-256 hash-chain audit logs**, **AES-256-GCM** encrypted storage, and automated **LGPD/DSAR** governance.
- **Production Performance Engineering:** Native Go agent running under **`20 MB RAM`** with SQLite offline store-and-forward, MySQL unbuffered chunked streaming for multi-million-row datasets, and real-time collaborative WebSocket engines.

> 🔒 **Why are the source repositories private?**  
> All 10 production systems run live in corporate environments under intellectual property and LGPD data-protection policies. Each system below is documented through an in-depth **Architecture Case Study** covering design decisions, trade-offs, security controls, and system diagrams.

---

## Featured Systems (Deep-Dive Case Studies)

### 1. Spektr RMM Enterprise — Remote Monitoring, Patching & Self-Healing
`Go 1.26` · `Fastify 5` · `Next.js 16` · `React 19` · `Redis` · `MySQL 8` · `WebSockets` · `SQLite`
- Engineered a **native Windows agent in Go (`<20 MB RAM`)** using WMI, Win32/WTS remote desktop hooks, persistent WSS TLS telemetry, and a local SQLite store-and-forward queue for zero data loss offline.
- Delivered 1-click software deployment & Winget patching, automated self-healing playbooks, predictive AI alerts, and omnichannel incident webhooks (WhatsApp, Teams, Slack).
- 👉 **[Read Architecture Case Study](case-studies/01-spektr-rmm.md)**

### 2. Corporate Portal & Custom OIDC Identity Provider
`Next.js 16` · `TypeScript` · `Drizzle ORM` · `MySQL 8` · `Jose (JWKS)` · `WebAuthn` · `Vitest`
- Designed a central **OpenID Connect Identity Provider (`RS256/JWKS`, PKCE)** federating authentication across the entire 10-app corporate suite, paired with **FIDO2 Passkeys** and QR/NFC Kiosk Mode with thermal receipt printing.
- Built ERP synchronization + AI analytical workflows, **SHA-256 hash-chain** immutable audit trails, **AES-256-GCM** encrypted document vaults, and automated LGPD/DSAR retention policies.
- 👉 **[Read Architecture Case Study](case-studies/02-enterprise-portal-oidc-idp.md)**

### 3. Real-Time Treasury (DFC) & High-Volume WMS Heatmap
`Node.js` · `Express 5` · `WebSockets (ws)` · `PHP 8` · `MySQL 8 (PDO Unbuffered Streaming)`
- **Treasury / Cash Flow (DFC):** Direct cash-flow statements and multi-year rolling forecasts with **real-time multi-user budget cell collaboration** over WebSockets and resilient database failover.
- **WMS Warehouse Heatmap:** Interactive warehouse thermal map (Aisles × Racks × Levels) streaming millions of inventory movements via **PDO unbuffered JSON chunked streaming** with flat memory usage, IP Guard, and 2FA OTP.
- 👉 **[Treasury Case Study](case-studies/04-treasury-dfc-realtime.md)** &nbsp;·&nbsp; **[WMS Streaming Case Study](case-studies/05-wms-heatmap-streaming.md)**

---

## Enterprise Ecosystem Architecture

```mermaid
flowchart TB
    IdP["Corporate Portal & OIDC IdP<br/>Next.js 16 · RS256 JWKS · FIDO2 Passkeys"]

    subgraph Operations["Operations & Logistics"]
        AG["Dock Scheduling<br/>Express 5 · PDFKit · QR Code"]
        WMS["WMS Warehouse Heatmap<br/>PHP 8 · PDO Unbuffered Streaming"]
        FLEET["Fleet OTIF Control Tower<br/>Express 5 · Leaflet · OpenStreetMap"]
    end

    subgraph Corporate["Finance, Governance & Experience"]
        PLAN["Central-Plan & NIP<br/>Next.js 16 · RBAC · SLA · OTP"]
        DFC["Treasury / Cash Flow (DFC)<br/>Express 5 · WebSockets Real-Time"]
        LEGAL["Legal Intelligence Radar<br/>Express 5 · Python FastAPI · Cron"]
        CX["Customer Experience (NPS)<br/>Express 5 · Chart.js · QR Totems"]
        DS["Corporate Design System<br/>Zero-Dep Node HTTP · 503 SVGs"]
    end

    subgraph Infra["IT Operations & RMM"]
        RMM_API["Spektr RMM Backend<br/>Fastify 5 · WebSocket · Redis · AI"]
        RMM_UI["Spektr RMM Dashboard<br/>Next.js 16 · React 19 · Tailwind 4"]
        AGENT["Windows Agent<br/>Go 1.26 · WMI · SQLite · Winget · RDP"]
    end

    IdP -->|SSO OIDC PKCE / JWT RS256| Operations
    IdP -->|SSO OIDC PKCE / JWT RS256| Corporate
    AGENT <-->|WSS TLS + Store-and-Forward| RMM_API
    RMM_API <--> RMM_UI
```

---

## Production Portfolio — All 10 Architecture Case Studies

| # | System | Core Stack | Engineering Focus | Case Study |
| :-: | :--- | :--- | :--- | :---: |
| **01** | **Spektr RMM Enterprise** | `Go 1.26`, `Fastify 5`, `Next.js 16`, `Redis`, `MySQL 8` | Native `<20MB` Windows agent, persistent WSS, SQLite offline queue, Winget patching, RDP & predictive AI. | [Read →](case-studies/01-spektr-rmm.md) |
| **02** | **Corporate Portal & OIDC IdP** | `Next.js 16`, `TypeScript`, `Drizzle`, `Jose`, `WebAuthn`, `Vitest` | Custom OIDC IdP (`RS256/JWKS`), FIDO2 Passkeys, Kiosk QR/NFC, SHA-256 hash chain, AES-256-GCM & LGPD. | [Read →](case-studies/02-enterprise-portal-oidc-idp.md) |
| **03** | **Central-Plan & NIP Module** | `Next.js 16`, `Drizzle ORM`, `MySQL 8`, `Tailwind`, `PWA` | Kanban SLA tracker, server-side RBAC (`HttpOnly` JWT), automated A4 PDF generation & passwordless OTP consent. | [Read →](case-studies/03-central-plan-workflow-sla.md) |
| **04** | **Treasury & Cash Flow (DFC)** | `Node.js`, `Express 5`, `WebSockets (ws)`, `MySQL 8` | Direct cash flow, multi-year rolling forecast, real-time collaborative budget editing & resilient DB failover. | [Read →](case-studies/04-treasury-dfc-realtime.md) |
| **05** | **WMS Warehouse Heatmap** | `PHP 8`, `MySQL 8`, `PDO Unbuffered Stream`, `Vanilla JS` | Interactive warehouse thermal map streaming millions of records with constant memory, IP Guard & 2FA OTP. | [Read →](case-studies/05-wms-heatmap-streaming.md) |
| **06** | **Dock Scheduling** | `Node.js`, `Express 5`, `Zod 4`, `PDFKit`, `QRCode`, `Python` | Yard & supplier dock slots, digital PDF + QR gate passport and daily Python ETL pipeline (`ODS → XLSX`). | [Read →](case-studies/06-dock-scheduling.md) |
| **07** | **Fleet OTIF Control Tower** | `Node.js`, `Express 5`, `MySQL 8 Views`, `Leaflet 1.9`, `OSM` | Georeferenced fleet map tracking OTIF KPIs, invoice/tonnage volume, driver ranking & parallel filter queries. | [Read →](case-studies/07-fleet-otif-map.md) |
| **08** | **Legal Intelligence Radar** | `Express 5`, `Python FastAPI`, `MySQL 8`, `SQLite`, `Cron` | Automated gazette & CNJ lawsuit monitoring, SHA-256 deduplication, dual Node/FastAPI services & webhook alerts. | [Read →](case-studies/08-legal-radar-escavador.md) |
| **09** | **Customer Experience (NPS)** | `Node.js`, `Express 5`, `MySQL 8`, `Chart.js 4`, `QRCode` | Dynamic QR/Kiosk NPS & CSAT capture across 11 journey touchpoints, detractor alerts & LGPD anonymization. | [Read →](case-studies/09-customer-experience-nps.md) |
| **10** | **Corporate Design System** | `Node.js Native HTTP (0 deps)`, `CSS Tokens`, `503 SVGs`, `OIDC` | Zero-dependency production UI library, 503 Lucide SVG catalog, WCAG 2.1 AA contrast & OIDC PKCE auth. | [Read →](case-studies/10-corporate-design-system.md) |

---

## Core Technical Stack

| Domain | Technologies Used in Production |
| :--- | :--- |
| **Frontend & UI** | `TypeScript` · `Next.js 16` · `React 18/19` · `Tailwind CSS` · `PWA` · `Leaflet` · `Chart.js` · `WCAG 2.1 AA` |
| **Backend & APIs** | `Node.js` · `Fastify 5` · `Express 5` · `Python (FastAPI)` · `PHP 8` · `WebSockets (WSS)` · `Zod` · `REST` |
| **Systems & Automation** | `Go 1.26` · `Windows WMI / Win32 / WTS` · `SQLite (Store-and-Forward)` · `Cron / ETL Pipelines` |
| **Data & Caching** | `MySQL 8` · `Drizzle ORM` · `Redis (Pub/Sub & Cache)` · `SQL Optimization` · `PDO Unbuffered Streaming` |
| **Security & DevSecOps** | `OIDC (IdP/RP, PKCE)` · `JWT RS256/JWKS` · `FIDO2/WebAuthn` · `AES-256-GCM` · `SHA-256 Hash Chain` · `LGPD` · `Vitest` · `GitHub Actions` |

---

## Let's Connect

Open to **Senior Full-Stack Engineer**, **Tech Lead**, and **Software Architect** opportunities — **Remote (Brazil & International)**.

<p>
  <a href="https://www.linkedin.com/in/breno-mattos-vilela">
    <img src="https://img.shields.io/badge/LinkedIn-breno--mattos--vilela-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn Profile" />
  </a>
</p>
