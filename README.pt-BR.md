<div align="center">

# Breno Mattos Vilela

**Engenheiro Full-Stack Sênior · Arquiteto de Software · Sistemas & DevSecOps**

*Arquitetando, desenvolvendo e operando ecossistemas corporativos de missão crítica de ponta a ponta — de Provedores de Identidade OIDC e agentes Windows nativos em Go a plataformas financeiras e logísticas em tempo real.*

<p>
  <a href="https://www.linkedin.com/in/breno-mattos-vilela">
    <img src="https://img.shields.io/badge/LinkedIn-Conectar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="README.md">
    <img src="https://img.shields.io/badge/Language-Read_in_English-1E293B?style=for-the-badge" alt="Read in English" />
  </a>
  <img src="https://img.shields.io/badge/Disponível-Remoto_(Brasil_%26_Exterior)-00965E?style=for-the-badge" alt="Disponível Remoto" />
</p>

<sub>
  📍 <strong>Brasil · Remoto (UTC-3)</strong> &nbsp;|&nbsp;
  🗣️ <strong>Idiomas:</strong> Português (Nativo) · Inglês (Intermediário) · Espanhol (Intermediário)
</sub>

</div>

---

## Resumo Executivo

Sou **Engenheiro Full-Stack Sênior** especialista em **TypeScript, Node.js, Next.js, React, SQL e Go**, atuando com responsabilidade ponta a ponta: arquitetura de sistemas, desenvolvimento backend/frontend, segurança da informação e operação em produção.

Arquitetei e coloquei em produção um **ecossistema corporativo integrado com mais de 10 aplicações**, cobrindo Identidade Federada (OIDC IdP próprio), Monitoramento e Gestão Remota de TI (RMM com agente nativo em Go), Tesouraria em tempo real, Fluxos de SLA, Inteligência Jurídica e Logística de alto volume (WMS e Frotas).

- **Atuação Full-Stack & Sistemas:** Domínio contínuo da interface em React/Next.js até APIs em Node.js/Fastify/Express, tuning de queries SQL, WebSockets, Redis Pub/Sub e serviços nativos Windows em Go.
- **Segurança & Compliance por Design:** Construção de **OIDC Identity Provider (`RS256/JWKS` + PKCE)**, **Passkeys FIDO2/WebAuthn**, trilha de auditoria imutável em **Hash Chain SHA-256**, criptografia **AES-256-GCM** e governança automatizada **LGPD/DSAR**.
- **Engenharia de Alta Performance:** Agente nativo em Go consumindo **`<20 MB de RAM`** com fila offline SQLite (*store-and-forward*), *unbuffered chunked streaming* em MySQL para milhões de registros e edição colaborativa em tempo real via WebSockets.

> 🔒 **Por que os repositórios de código são privados?**  
> Os 10 sistemas operam em produção corporativa sob políticas de propriedade intelectual e conformidade LGPD. Cada projeto abaixo está documentado em um **Estudo de Caso Arquitetural** detalhando decisões técnicas, trade-offs, controles de segurança e diagramas.

---

## Projetos em Destaque (Deep-Dive)

### 1. Spektr RMM Enterprise — Monitoramento Remoto, Patching & Self-Healing
`Go 1.26` · `Fastify 5` · `Next.js 16` · `React 19` · `Redis` · `MySQL 8` · `WebSockets` · `SQLite`
- Desenvolvimento de **agente Windows nativo em Go (`<20 MB RAM`)** com telemetria persistente WSS TLS, WMI, RDP Win32/WTS e fila offline SQLite (*store-and-forward*) sem perda de eventos.
- Patching automatizado via Winget e instalação 1-clique, rotinas de *self-healing*, alertas preditivos com IA e webhooks omnichannel (WhatsApp, Teams, Slack).
- 👉 **[Ler Estudo de Caso Arquitetural](case-studies/01-spektr-rmm.md)**

### 2. Portal Corporativo & Provedor de Identidade OIDC
`Next.js 16` · `TypeScript` · `Drizzle ORM` · `MySQL 8` · `Jose (JWKS)` · `WebAuthn` · `Vitest`
- Arquitetura de **OIDC Identity Provider próprio (`RS256/JWKS`, PKCE)** federando o SSO de todo o ecossistema, integrado a **Passkeys FIDO2** e Modo Totem QR/NFC com impressão térmica.
- Sincronização com ERP + motor analítico com IA, auditoria imutável em **Hash Chain SHA-256**, cofre de anexos **AES-256-GCM** e rotinas automatizadas de conformidade LGPD/DSAR.
- 👉 **[Ler Estudo de Caso Arquitetural](case-studies/02-enterprise-portal-oidc-idp.md)**

### 3. Tesouraria em Tempo Real (DFC) & Mapa Térmico WMS de Alto Volume
`Node.js` · `Express 5` · `WebSockets (ws)` · `PHP 8` · `MySQL 8 (PDO Unbuffered Streaming)`
- **Tesouraria / Fluxo de Caixa (DFC):** Demonstrativo direto e *rolling forecast* plurianual com **edição colaborativa simultânea em tempo real** via WebSockets e failover resiliente de banco de dados.
- **Mapa Térmico WMS:** Mapa interativo de armazém (Ruas × Prédios × Níveis) transmitindo milhões de movimentações via **PDO Unbuffered JSON Chunked Streaming** com consumo estável de RAM, IP Guard e 2FA OTP.
- 👉 **[Estudo de Caso — DFC](case-studies/04-treasury-dfc-realtime.md)** &nbsp;·&nbsp; **[Estudo de Caso — WMS](case-studies/05-wms-heatmap-streaming.md)**

---

## Arquitetura do Ecossistema Corporativo

```mermaid
flowchart TB
    IdP["Portal Corporativo & OIDC IdP<br/>Next.js 16 · RS256 JWKS · FIDO2 Passkeys"]

    subgraph Operations["Operações & Logística"]
        AG["Agendamento de Docas<br/>Express 5 · PDFKit · QR Code"]
        WMS["Mapa Térmico WMS<br/>PHP 8 · PDO Unbuffered Streaming"]
        FLEET["Torre de Frotas (OTIF)<br/>Express 5 · Leaflet · OpenStreetMap"]
    end

    subgraph Corporate["Finanças, Governança & Experiência"]
        PLAN["Central-Plan & NIP<br/>Next.js 16 · RBAC · SLA · OTP"]
        DFC["Tesouraria / DFC<br/>Express 5 · WebSockets Real-Time"]
        LEGAL["Radar Jurídico<br/>Express 5 · Python FastAPI · Cron"]
        CX["Experiência do Cliente (NPS)<br/>Express 5 · Chart.js · Totens QR"]
        DS["Design System Corporativo<br/>Node HTTP (0 deps) · 503 SVGs"]
    end

    subgraph Infra["Operações de TI & RMM"]
        RMM_API["Spektr RMM Backend<br/>Fastify 5 · WebSocket · Redis · IA"]
        RMM_UI["Spektr RMM Dashboard<br/>Next.js 16 · React 19 · Tailwind 4"]
        AGENT["Agente Windows<br/>Go 1.26 · WMI · SQLite · Winget · RDP"]
    end

    IdP -->|SSO OIDC PKCE / JWT RS256| Operations
    IdP -->|SSO OIDC PKCE / JWT RS256| Corporate
    AGENT <-->|WSS TLS + Store-and-Forward| RMM_API
    RMM_API <--> RMM_UI
```

---

## Portfólio em Produção — Todos os 10 Estudos de Caso

| # | Sistema | Stack Principal | Destaques de Engenharia | Estudo de Caso |
| :-: | :--- | :--- | :--- | :---: |
| **01** | **Spektr RMM Enterprise** | `Go 1.26`, `Fastify 5`, `Next.js 16`, `Redis`, `MySQL 8` | Agente Windows `<20MB RAM`, WSS persistente, fila offline SQLite, patching Winget, RDP e IA preditiva. | [Ler →](case-studies/01-spektr-rmm.md) |
| **02** | **Portal Corporativo & OIDC IdP** | `Next.js 16`, `TypeScript`, `Drizzle`, `Jose`, `WebAuthn`, `Vitest` | OIDC IdP (`RS256/JWKS`), Passkeys FIDO2, Totem QR/NFC, Hash Chain SHA-256, AES-256-GCM e LGPD. | [Ler →](case-studies/02-enterprise-portal-oidc-idp.md) |
| **03** | **Central-Plan & Módulo NIP** | `Next.js 16`, `Drizzle ORM`, `MySQL 8`, `Tailwind`, `PWA` | Esteira Kanban com SLA, RBAC server-side (`JWT HttpOnly`), PDF A4 automatizado e aceite via OTP sem login. | [Ler →](case-studies/03-central-plan-workflow-sla.md) |
| **04** | **Tesouraria & Fluxo de Caixa (DFC)** | `Node.js`, `Express 5`, `WebSockets (ws)`, `MySQL 8` | DFC direto, rolling forecast plurianual, colaboração em tempo real via WebSockets e failover de banco. | [Ler →](case-studies/04-treasury-dfc-realtime.md) |
| **05** | **Mapa Térmico WMS** | `PHP 8`, `MySQL 8`, `PDO Unbuffered Stream`, `Vanilla JS` | Mapa interativo de armazém transmitindo milhões de movimentações sem estouro de RAM, IP Guard e 2FA OTP. | [Ler →](case-studies/05-wms-heatmap-streaming.md) |
| **06** | **Agendamento de Docas** | `Node.js`, `Express 5`, `Zod 4`, `PDFKit`, `QRCode`, `Python` | Janelas de recebimento de fornecedores, passaporte digital PDF + QR Code e pipeline Python (`ODS → XLSX`). | [Ler →](case-studies/06-dock-scheduling.md) |
| **07** | **Mapa de Entregas (OTIF)** | `Node.js`, `Express 5`, `MySQL 8 Views`, `Leaflet 1.9`, `OSM` | Torre de controle georreferenciada com OTIF, volume/tonelagem, ranking de motoristas e filtros paralelos. | [Ler →](case-studies/07-fleet-otif-map.md) |
| **08** | **Radar Jurídico (Escavador)** | `Express 5`, `Python FastAPI`, `MySQL 8`, `SQLite`, `Cron` | Monitoramento de Diários Oficiais e CNJ, deduplicação SHA-256, backend dual Node/FastAPI e alertas webhook. | [Ler →](case-studies/08-legal-radar-escavador.md) |
| **09** | **Experiência do Cliente (NPS)** | `Node.js`, `Express 5`, `MySQL 8`, `Chart.js 4`, `QRCode` | Totens e QR Codes de NPS/CSAT em 11 pontos da jornada, alertas de detratores e anonimização LGPD. | [Ler →](case-studies/09-customer-experience-nps.md) |
| **10** | **Design System Corporativo** | `Node.js Native HTTP (0 deps)`, `CSS Tokens`, `503 SVGs`, `OIDC` | Biblioteca visual com zero dependências externas em produção, 503 ícones SVG, WCAG 2.1 AA e OIDC PKCE. | [Ler →](case-studies/10-corporate-design-system.md) |

---

## Stack Técnica Principal

| Domínio | Tecnologias em Produção |
| :--- | :--- |
| **Frontend & UI** | `TypeScript` · `Next.js 16` · `React 18/19` · `Tailwind CSS` · `PWA` · `Leaflet` · `Chart.js` · `WCAG 2.1 AA` |
| **Backend & APIs** | `Node.js` · `Fastify 5` · `Express 5` · `Python (FastAPI)` · `PHP 8` · `WebSockets (WSS)` · `Zod` · `REST` |
| **Sistemas & Automação** | `Go 1.26` · `Windows WMI / Win32 / WTS` · `SQLite (Store-and-Forward)` · `Cron / Pipelines ETL` |
| **Dados & Cache** | `MySQL 8` · `Drizzle ORM` · `Redis (Pub/Sub & Cache)` · `Otimização SQL` · `PDO Unbuffered Streaming` |
| **Segurança & DevSecOps** | `OIDC (IdP/RP, PKCE)` · `JWT RS256/JWKS` · `FIDO2/WebAuthn` · `AES-256-GCM` · `Hash Chain SHA-256` · `LGPD` · `Vitest` · `GitHub Actions` |

---

## Vamos Conversar

Aberto a oportunidades como **Engenheiro Full-Stack Sênior**, **Tech Lead** ou **Arquiteto de Software** — **Remoto (Brasil e Exterior)**.

<p>
  <a href="https://www.linkedin.com/in/breno-mattos-vilela">
    <img src="https://img.shields.io/badge/LinkedIn-breno--mattos--vilela-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Perfil LinkedIn" />
  </a>
</p>
