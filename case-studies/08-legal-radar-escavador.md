# 08 — Legal Intelligence Radar (Monitoramento Jurídico & Diários Oficiais)

> **Categoria:** LegalTech · Automação de Processos · Alertas Multicanal  
> **Stack:** `Node.js Express 5.3` · `Python 3 (FastAPI 0.165 + Uvicorn + a2wsgi)` · `MySQL 8` · `SQLite (sql.js)` · `node-cron` · `Nodemailer` · `WhatsApp Webhooks`

---

## 🎯 Visão Geral & Problema Resolvido

Plataforma automatizada de inteligência jurídica para prevenir revelia e perda de prazos. Monitora continuamente publicações em Diários Oficiais (DJEs/DOU) e movimentações processuais nos tribunais (TJs, TRTs, TRFs, STJ/STF) para CNPJs da empresa e análise de risco de parceiros comerciais.

---

## 🏗️ Arquitetura Dual (Node.js + Python FastAPI)

```mermaid
flowchart LR
    EXT["API Jurídica V2<br/>Diários Oficiais & CNJ"]
    WORKER["Robô de Captura & Cron<br/>Deduplicação SHA-256"]
    DB[("MySQL 8 Produção<br/>+ SQLite Fallback")]
    ALERT["Motor de Alertas<br/>E-mail Timbrado + WhatsApp Webhooks"]
    UI["Painel Jurídico Web<br/>SSO OIDC · Timeline Processual"]

    EXT --> WORKER --> DB
    WORKER --> ALERT
    DB <--> UI
```

---

## 💡 Arquitetura & Destaques Técnicos

- **Backend Dual (Node.js + Python FastAPI):** API principal em **Express 5** com alternativa ASGI/WSGI em **FastAPI 0.165 + Uvicorn + `a2wsgi`**, permitindo execução flexível em diferentes runtimes.
- **Normalização & Deduplicação Criptográfica:** Cada movimentação capturada passa por higienização e hash SHA-256 para eliminar alertas duplicados.
- **Notificações Multicanal & Agendamento:** Relatório executivo semanal automatizado via `node-cron`, disparo imediato de audiências/sentenças por e-mail HTML timbrado e integração interativa com **WhatsApp (botões de confirmação via webhook)**.
- **Segurança & LGPD:** Autenticação federada via SSO OIDC com o Portal, sanitização XSS e dossiê de privacidade LGPD.

---

[← Voltar ao Perfil](../README.md)
