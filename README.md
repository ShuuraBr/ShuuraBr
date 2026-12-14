# Hi, I'm Breno Mattos Vilela 👋

**Systems Analyst · Software Architect · Full-Stack & Systems Engineer**  
*Designing, building, and operating mission-critical enterprise ecosystems — from Go Windows agents and OIDC Identity Providers to real-time financial platforms and logistics intelligence.*

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Fastify](https://img.shields.io/badge/Fastify_5-000000?style=flat-square&logo=fastify&logoColor=white)](https://fastify.dev/)
[![Go](https://img.shields.io/badge/Go_1.26-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![Python](https://img.shields.io/badge/Python_FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PHP](https://img.shields.io/badge/PHP_8-777BB4?style=flat-square&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL_8-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

---

## 🧭 Sobre Mim / About Me

Analista de Sistemas e Engenheiro Full-Stack focado em **arquitetura de software ponta a ponta**, segurança (**DevSecOps & LGPD**) e sistemas corporativos de alta disponibilidade.

Arquitetei e coloquei em produção um **ecossistema integrado com 10+ aplicações corporativas** cobrindo Identidade Federada (OIDC IdP), RH/Folha com IA, Monitoramento Remoto de TI (RMM com agente nativo em Go), Tesouraria em tempo real, Planejamento/SLA, Inteligência Jurídica e Logística WMS/Frotas.

> 🔒 *Por política de segurança, propriedade intelectual e conformidade LGPD, o código-fonte de produção permanece em repositórios privados. Abaixo estão os **Case Studies Arquiteturais** detalhando decisões técnicas, diagramas e problemas resolvidos em cada sistema.*

---

## 🏗️ Arquitetura do Ecossistema Corporativo

```mermaid
flowchart TB
    IdP["Corporate Portal & OIDC IdP<br/>Next.js 16 · RS256 JWKS · FIDO2 Passkeys"]

    subgraph Operations["Operações & Logística"]
        AG["Dock Scheduling<br/>Express 5 · PDFKit · QR Code"]
        WMS["WMS Warehouse Heatmap<br/>PHP 8 · PDO Unbuffered Streaming"]
        FLEET["Fleet OTIF Control Tower<br/>Express 5 · Leaflet · OpenStreetMap"]
    end

    subgraph Corporate["Gestão, Finanças & Compliance"]
        PLAN["Central-Plan & NIP<br/>Next.js 16 · RBAC · SLA · OTP"]
        DFC["Treasury / Cash Flow (DFC)<br/>Express 5 · WebSockets Real-Time"]
        LEGAL["Legal Intelligence Radar<br/>Express 5 · Python FastAPI · Cron"]
        CX["Customer Experience / NPS<br/>Express 5 · Chart.js · QR Totems"]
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

## 📂 Project READMEs & Architecture Case Studies (10 Sistemas em Produção)

| # | Projeto | Stack Principal | Destaques de Engenharia | README / Case Study |
| :-: | :--- | :--- | :--- | :---: |
| **01** | **Spektr RMM Enterprise** | `Go 1.26`, `Fastify 5`, `Next.js 16`, `React 19`, `Redis`, `MySQL 8` | Agente Windows nativo (<20MB RAM), WebSocket persistente, fila offline SQLite, Patching Winget & App Store 1-clique, Self-Healing, RDP Win32/WTS, IA preditiva e webhooks (WhatsApp/Teams/Slack). | [Ler README →](case-studies/01-spektr-rmm.md) |
| **02** | **Corporate Portal & OIDC IdP** | `Next.js 16`, `TypeScript`, `Drizzle ORM`, `MySQL 8`, `Jose`, `WebAuthn`, `Vitest` | Provedor de Identidade OIDC (RS256/JWKS), Passkeys FIDO2, Modo Totem QR/NFC + cupom térmico, Sync ERP + Motor Analítico IA, Auditoria Hash Chain SHA-256, anexos AES-256-GCM e compliance LGPD/DSAR. | [Ler README →](case-studies/02-enterprise-portal-oidc-idp.md) |
| **03** | **Central-Plan & Módulo NIP** | `Next.js 16`, `Drizzle ORM`, `MySQL 8`, `Tailwind`, `PWA` | Esteira Kanban com cronômetro SLA, blindagem RBAC server-side (`proxy.ts` + JWT HttpOnly), Módulo NIP com geração de PDF A4 timbrado e assinatura de consentimento sem login via OTP por e-mail. | [Ler README →](case-studies/03-central-plan-workflow-sla.md) |
| **04** | **Treasury & Cash Flow (DFC)** | `Node.js`, `Express 5`, `WebSockets (ws)`, `MySQL 8` | Demonstrativo de Fluxo de Caixa Direto, Rolling Forecast plurianual, colaboração em células orçamentárias em tempo real via WebSockets e failover resiliente de banco de dados. | [Ler README →](case-studies/04-treasury-dfc-realtime.md) |
| **05** | **WMS Warehouse Heatmap** | `PHP 8`, `MySQL 8`, `PDO Unbuffered Stream`, `Vanilla JS` | Mapa térmico interativo de armazém (Ruas × Prédios × Níveis) transmitindo milhões de movimentações via **PDO Unbuffered JSON Chunked Streaming** sem estouro de RAM, com IP Guard + 2FA OTP. | [Ler README →](case-studies/05-wms-heatmap-streaming.md) |
| **06** | **Agendamento de Docas** | `Node.js`, `Express 5`, `Zod 4`, `PDFKit`, `QRCode`, `Python` | Controle de pátio e recebimento de fornecedores com janelas inteligentes, passaporte digital PDF + QR Code para check-in na portaria e pipeline diário Python (ODS → XLSX). | [Ler README →](case-studies/06-dock-scheduling.md) |
| **07** | **Mapa de Entregas (OTIF)** | `Node.js`, `Express 5`, `MySQL 8 Views`, `Leaflet 1.9`, `OSM` | Torre de controle de frotas em mapa interativo georreferenciado com indicadores OTIF, volume de notas/tonelagem, ranking de motoristas e carregamento paralelo de filtros. | [Ler README →](case-studies/07-fleet-otif-map.md) |
| **08** | **Radar Jurídico (Escavador)** | `Express 5`, `Python FastAPI`, `MySQL 8`, `SQLite`, `Cron` | Monitoramento automatizado de Diários Oficiais e processos CNJ (API V2), deduplicação SHA-256, backend dual Node/FastAPI e alertas multicanal via SMTP + WhatsApp Webhooks. | [Ler README →](case-studies/08-legal-radar-escavador.md) |
| **09** | **Experiência do Cliente (NPS)** | `Node.js`, `Express 5`, `MySQL 8`, `Chart.js 4`, `QRCode` | Totens e QR Codes dinâmicos de satisfação (NPS/CSAT) em 11 setores da jornada do cliente, ranking nominal de atendimento, alertas de detratores e anonimato LGPD. | [Ler README →](case-studies/09-customer-experience-nps.md) |
| **10** | **Corporate Design System** | `Node.js Native HTTP (0 deps)`, `CSS Tokens`, `503 SVGs`, `OIDC PKCE` | Biblioteca visual corporativa com zero dependências externas em produção, FOCO Studio, catálogo de 503 ícones Lucide SVG, contraste WCAG 2.1 AA e autenticação OIDC PKCE. | [Ler README →](case-studies/10-corporate-design-system.md) |

---

## 🔐 Segurança, Performance & Engenharia

- **Identidade & Criptografia:** OpenID Connect (IdP & RP com PKCE), Passkeys FIDO2/WebAuthn, JWT RS256/JWKS, Hash Chain SHA-256 para trilha de auditoria imutável, criptografia AES-256-GCM com rotação segura de chaves.
- **Compliance & DevSecOps:** Governança LGPD/ANPD (DSAR, anonimização, expurgo automatizado), CSP, proteção anti-bot (Turnstile), sanitização XSS/SQLi, 12-Factor App, testes automatizados (Vitest + GitHub Actions).
- **Sistemas & Performance:** Agentes nativos em Go, WebSockets de baixa latência, Redis Pub/Sub, MySQL Unbuffered Streaming, connection pooling resiliente e PWA offline-first.

---

## 📈 Engineering Highlights

| Metric / Pillar | Scope in Production |
| :--- | :--- |
| **Production Applications** | `10+` integrated corporate systems architected & operated end-to-end |
| **Languages & Runtimes** | `TypeScript` · `JavaScript (Node.js)` · `Go 1.26` · `Python (FastAPI)` · `PHP 8` · `SQL` |
| **Identity & Security** | Custom `OIDC IdP (RS256/JWKS)` · `FIDO2 Passkeys` · `AES-256-GCM` · `SHA-256 Hash Chain` · `LGPD/DSAR` |
| **Real-Time & Systems** | Native Go Windows RMM Agent (`<20MB RAM`) · `WebSockets (WSS)` · `Redis Pub/Sub` · `PDO Unbuffered Streaming` |

> *Most daily development happens inside private enterprise repositories — enable **Private Contributions** on GitHub's native contribution graph below to view overall activity.*
