# Case Study 01 — Spektr RMM Enterprise (Remote Monitoring & Management)

> **Categoria:** Sistemas Distribuídos · Agente Windows em Go · Telemetria Real-Time · IA Preditiva  
> **Stack:** `Go 1.26` · `Fastify 5` · `Next.js 16` · `React 19` · `Tailwind CSS 4` · `Redis` · `MySQL 8` · `SQLite`

---

## 🎯 Problema de Negócio

Substituir múltiplas ferramentas comerciais fragmentadas e de alto custo por dispositivo (acesso remoto, inventário de hardware/software, monitoramento de saúde e patching) por uma plataforma proprietária multi-tenant, leve e extensível.

---

## 🏗️ Arquitetura Técnica

```mermaid
flowchart LR
    subgraph Endpoints["Windows Workstations & Servers"]
        AG["Windows Service Agent (Go 1.26)<br/>WMI · Winget · Win32/WTS · Self-Healing"]
        SQ[("SQLite Local Buffer<br/>Store-and-Forward")]
        AG <--> SQ
    end

    subgraph Cloud["Backend Core (Fastify 5 + Workers)"]
        API["REST + WebSocket Gateway<br/>@fastify/websocket · Zod 4 · HMAC"]
        RD[("Redis Pub/Sub & Cache")]
        DB[("MySQL 8<br/>Time-Partitioned Telemetry")]
        AI["Predictive AI Worker<br/>Claude · Gemini · OpenAI"]
        WH["Alert Webhooks<br/>WhatsApp · Teams · Slack"]
        API <--> RD
        API <--> DB
        AI <--> DB
        API --> WH
    end

    subgraph UI["Management Console"]
        FE["Next.js 16 + React 19 + TanStack Query<br/>Recharts · MapLibre · Web Terminal · RDP Canvas"]
    end

    AG <-->|WSS TLS 1.3 + Backoff Jitter| API
    FE <-->|REST + Live Stream| API
```

---

## 💡 Desafios de Engenharia & Soluções

1. **Agente Windows Ultraleve (< 20 MB RAM / < 0.5% CPU):**
   - Compilado nativamente em **Go 1.26** rodando como Windows Service (`golang.org/x/sys/windows`), com blindagem contra encerramento acidental e compatibilidade com `sc.exe` em sistemas `pt-BR`.
   - Coleta contínua de CPU, RAM, discos/SMART, temperatura, processos e inventário de software via WMI.
2. **Resiliência Offline (Store-and-Forward):**
   - Fila local persistente em **SQLite (`modernc.org/sqlite`, 100% pure Go sem CGO)** armazena telemetria e comandos durante quedas de rede, descarregando em lote assim que o túnel WebSocket reconecta.
3. **Auto-Update In-Place & Patching 3rd-Party via Winget:**
   - Atualização remota automatizada do binário via verificação SHA-256 + rename atômico e runner auxiliar, sem derrubar o serviço permanentemente.
   - Gestão de patches de terceiros e **App Store 1-clique** integrados ao Winget CLI.
4. **Desktop Remoto (RDP) sem Dependências Externas:**
   - Captura e controle via APIs Win32 nativas (`WTSQueryUserToken`, `CreateProcessAsUser`), operando inclusive em telas de bloqueio/UAC com popup de autorização WTS.
5. **Motor Self-Healing & IA Preditiva:**
   - Regras condicionais executam remediação automática no endpoint quando métricas ou serviços entram em estado crítico.
   - Worker autônomo analisa tendências históricas (crescimento de disco, degradação de memória/rede) com suporte multimodelo (Anthropic, Google GenAI e OpenAI) e dispara alertas via webhooks (**WhatsApp, Microsoft Teams e Slack**).

---

[← Voltar ao Perfil](../README.md)
