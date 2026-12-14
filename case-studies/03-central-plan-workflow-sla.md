# Case Study 03 — Central-Plan & Módulo NIP (Workflow, Kanban & SLA Engine)

> **Categoria:** Gestão de Demandas Operacionais · RBAC Server-Side · PDF Timbrado · PWA Offline  
> **Stack:** `Next.js 16 (App Router)` · `TypeScript` · `Drizzle ORM` · `MySQL 8` · `Jose (JWT HttpOnly)` · `Tailwind CSS` · `Service Worker (PWA)`

---

## 🎯 Problema de Negócio

Substituir planilhas paralelas e trocas de e-mail desestruturadas entre lojas, logística, planejamento e diretoria por uma esteira operacional rastreável, com controle estrito de prazos (SLA), escalonamento formal de ocorrências (NIP) e assinaturas auditáveis.

---

## 🏗️ Fluxo Operacional & Segurança

```mermaid
flowchart LR
    REQ["Abertura de Demanda / NIP<br/>/solicitar · /nip/solicitar"]
    PROXY["RBAC Server-Side Proxy<br/>JWT HttpOnly + SSO OIDC"]
    KANBAN["Esteira Kanban & Gestão<br/>SLA Regressivo · Ctrl+V Prints"]
    OTP["Assinatura de Consentimento<br/>Sem Login via OTP E-mail"]
    PDF["Motor de Dossiê PDF A4<br/>Timbrado + Marca d'Água"]

    REQ --> PROXY --> KANBAN
    KANBAN --> OTP
    KANBAN --> PDF
```

---

## 💡 Desafios de Engenharia & Soluções

1. **Blindagem RBAC Server-Side & Login 100% SSO:**
   - Proteção centralizada no servidor (`proxy.ts`) validando cookies `JWT HttpOnly` emitidos após handshake OIDC com o Portal, segregando rotas e APIs por perfil (`DIRETORIA`, `SUPERVISOR`, `ANALISTA`, `SOLICITANTE`).
2. **Módulo NIP (Notificação Interna & Escalonamento):**
   - Fluxo dedicado com linha do tempo cronológica, anexos PDF, busca instantânea, follow-up com escalonamento automático e visualização executiva em modal de detalhes.
   - Geração de **PDF A4 timbrado com marca d'água** em todas as páginas via iframe dedicado de impressão, preservando ordem cronológica sem duplicação de página.
3. **Assinatura de Consentimento sem Login (OTP por E-mail):**
   - Permite que o solicitante valide ciência/assinatura de um termo ou ocorrência diretamente por link seguro com código OTP temporário enviado ao e-mail corporativo, garantindo autenticidade sem atrito.
4. **Resiliência & Produtividade Operacional:**
   - Error Boundaries isolados, **PWA offline (`sw.js`)**, colagem direta de capturas de tela via `Ctrl+V`, Matriz de SLA na tela inicial e cronômetro regressivo de vencimento.

---

[← Voltar ao Perfil](../README.md)
