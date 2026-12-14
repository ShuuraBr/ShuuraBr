# Case Study 06 — Logistics Suite: Dock Scheduling & Fleet OTIF Control Tower

> **Categoria:** Logística Inbound & Outbound · Georreferenciamento · Automação de Dados  
> **Stack:** `Node.js` · `Express 5` · `Zod 4` · `MySQL 8` · `PDFKit` · `QRCode` · `Leaflet 1.9` · `Python (Pandas + LibreOffice)`

---

## 🎯 Problema de Negócio

Organizar simultaneamente as duas pontas da operação logística:
1. **Inbound (Recebimento):** eliminar filas de caminhões no pátio, validar notas fiscais previamente e controlar ocupação das docas.
2. **Outbound (Entregas):** acompanhar rotas da frota em mapa georreferenciado, devoluções, tonelagem e pontualidade **OTIF** (*On-Time In-Full*).

---

## 🏗️ Arquitetura dos Dois Sistemas

```mermaid
flowchart TB
    subgraph Inbound["Dock Scheduling (Recebimento)"]
        SUP["Portal Público Transportadoras<br/>NF-e · Veículo · Janela"]
        AG_API["Express 5 + Zod 4 + Helmet<br/>Voucher PDF + QR Code"]
        PY["Python Pipeline<br/>ODS → XLSX (LibreOffice Headless)"]
        SUP --> AG_API
        PY --> AG_API
    end

    subgraph Outbound["Fleet OTIF Control Tower (Entregas)"]
        VIEWS[("MySQL Analytical Views<br/>KPIs · Mapa · Ranking Motoristas")]
        ENT_API["Express 5 API<br/>Pool Keep-Alive · Filtros Paralelos"]
        MAP["Leaflet + OpenStreetMap<br/>Clustering · Pins por Status OTIF"]
        VIEWS --> ENT_API --> MAP
    end
```

---

## 💡 Desafios de Engenharia & Soluções

1. **Passaporte Digital de Doca (PDFKit + QR Code):**
   - Fornecedores agendam janelas de descarga conforme capacidade da doca e tipo de carga; após triagem, o sistema gera voucher PDF com QR Code lido na portaria para transições auditáveis de status (`EM_PATIO` → `EM_DESCARGA` → `FINALIZADO`).
   - Validação rigorosa de payloads com **Zod 4**, rate limiting, Helmet e módulo de conformidade LGPD.
2. **Torre de Controle OTIF com Consultas Paralelas:**
   - Modelagem baseada em Views analíticas dedicadas (`vw_kpis_dashboard`, `vw_mapa_entregas`, `vw_ranking_motoristas`) com carregamento paralelo de filtros (`Promise.all`) e renderização geográfica leve via **Leaflet + OpenStreetMap**.
3. **Pipeline Automatizado de Ingestão Multi-Lojas (Python):**
   - Rotina Python com Pandas e LibreOffice Headless trata, higieniza cabeçalhos duplicados e consolida relatórios diários de entrada de 4 unidades em base unificada.

---

[← Voltar ao Perfil](../README.md)
