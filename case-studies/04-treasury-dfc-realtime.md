# Case Study 04 — Treasury & Cash Flow System (DFC Real-Time)

> **Categoria:** Finanças Corporativas · Colaboração em Tempo Real · Alta Disponibilidade  
> **Stack:** `Node.js` · `Express 5` · `WebSockets (ws)` · `MySQL 8 (Connection Pool)` · `OIDC SSO` · `Nodemailer`

---

## 🎯 Problema de Negócio

Fornecer à Diretoria e à Controladoria um Demonstrativo do Fluxo de Caixa Direto (DFC) vivo e plurianual (Rolling Forecast), eliminando conflitos de versão em planilhas financeiras e permitindo auditoria colaborativa de cada célula orçamentária em tempo real.

---

## 🏗️ Arquitetura Real-Time & Resiliência

```mermaid
flowchart TB
    FIN["Diretoria & Controladoria<br/>Grid Orçamentário + Marca d'Água Forense"]
    SRV["Express 5 + WebSocket Server (/ws)<br/>Broadcast por Papel RBAC"]
    MON["Health & Audit Monitors<br/>DB Ping 15s · Carga Analítica 5min"]
    DB[("MySQL 8 Pool<br/>Timezone BRT · Failover 503")]

    FIN <-->|REST + WS Real-Time| SRV
    SRV <--> DB
    MON --> DB
```

---

## 💡 Desafios de Engenharia & Soluções

1. **Colaboração em Tempo Real por Célula (`Ano=YYYY, Mes=MM`):**
   - Servidor WebSocket nativo (`ws`) mantém mapa de conexões por usuário e nível hierárquico (Diretoria Nível 1 vs. Controladoria Nível 2), fazendo broadcast instantâneo de eventos (`comentario:new`, `comentario:updated`) sem recarregar a planilha.
2. **Classificação de Falhas de Banco & Recuperação Sem Perda:**
   - Interceptor dedicado identifica códigos de queda de rede/pool (`PROTOCOL_CONNECTION_LOST`, `ECONNRESET`, `ETIMEDOUT`, SQLSTATE `08*`) e devolve HTTP `503` padronizado (`DB_OFFLINE`) para o cliente reconectar em segundo plano sem perder edições em tela.
   - Monitor proativo verifica conectividade a cada 15s e audita novas cargas financeiras automaticamente.
3. **Governança & Anti-Vazamento:**
   - Controle RBAC em 3 níveis, sanitização DOM contra XSS, logs de acesso e **marca d'água forense dinâmica** renderizada no frontend com identificação da sessão autenticada.

---

[← Voltar ao Perfil](../README.md)
