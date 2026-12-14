# Case Study 07 — Legal Intelligence Radar, CX/NPS & Corporate Design System

> **Categoria:** Automação Jurídica · Experiência do Cliente · Design Systems & UI Governance  
> **Stack:** `Node.js Express 5` · `Python FastAPI` · `MySQL 8` · `Chart.js 4` · `QRCode` · `Node Native HTTP` · `OIDC PKCE`

---

## 🎯 Visão Geral

Três soluções complementares construídas com foco em **minimalismo arquitetural** (escolhendo a menor complexidade necessária para cada domínio):

---

### 1. Legal Intelligence Radar (Monitoramento Jurídico)
- **Problema:** Prevenir perda de prazos processuais e automatizar o acompanhamento de publicações em Diários Oficiais e tribunais (TJs, TRTs, TRFs, STJ/STF).
- **Arquitetura:** Backend dual (**Node.js Express 5** + **Python FastAPI/Uvicorn com `a2wsgi`**), consumo autenticado de API jurídica V2, deduplicação por hash SHA-256, banco MySQL com fallback SQLite (`sql.js`), agendamento semanal via `node-cron` e alertas multicanal (SMTP + webhooks WhatsApp).

### 2. Customer Experience & NPS Platform (Totens QR Code)
- **Problema:** Medir continuamente satisfação (CSAT/NPS) em 11 setores físicos e logísticos da jornada do cliente com identificação opcional (LGPD) e ranking de atendimento.
- **Arquitetura:** Express 5 + MySQL2 + geração dinâmica de QR Codes por ponto de coleta + dashboards analíticos em **Chart.js 4** + autenticação federada SSO OIDC e alertas automáticos para notas detratoras.

### 3. Corporate Design System & Icon Studio (Zero Dependencies)
- **Problema:** Padronizar identidade visual, paleta de cores (WCAG 2.1 AA), tipografia e 503 ícones SVG entre todas as aplicações da companhia sem overhead de frameworks.
- **Arquitetura:** Servidor em **Node.js `http` nativo com zero dependências externas** (`package.json` sem `dependencies`) implementando proxy server-to-server de troca de tokens **OIDC PKCE (RFC 7636)**, além de fallback PHP para hospedagem compartilhada.

---

[← Voltar ao Perfil](../README.md)
