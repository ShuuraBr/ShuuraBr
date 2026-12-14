# 06 — Dock Scheduling & Yard Management System (Agendamento de Docas)

> **Categoria:** Logística Inbound · Controle de Pátio & Docas · Vouchers QR Code  
> **Stack:** `Node.js (ESM)` · `Express 5.3` · `MySQL 8` · `Zod 4` · `PDFKit` · `QRCode` · `Helmet` · `Multer` · `Python 3 (Pandas + LibreOffice)`

---

## 🎯 Visão Geral & Problema Resolvido

Sistema corporativo de gestão logística de recebimento e pátio para Centros de Distribuição de grande porte. Elimina filas de caminhões na portaria, gargalos de conferência e desencontros de notas fiscais (NF-e) entre fornecedores, transportadoras e equipe interna.

---

## 🏗️ Fluxo Operacional

```mermaid
flowchart LR
    SUP["Portal Público<br/>Fornecedor / Transportadora"]
    TRI["Triagem Logística<br/>Validação NF-e & Capacidade de Doca"]
    PDF["Voucher PDF + QR Code<br/>(PDFKit + QRCode)"]
    GATE["Portaria / Check-in<br/>EM_PATIO → EM_DESCARGA → FINALIZADO"]
    PY["Pipeline Python Diário<br/>ODS → XLSX (4 Lojas)"]

    SUP -->|Upload XML/DANFE + Veículo| TRI
    TRI -->|Aprovação| PDF --> GATE
    PY --> TRI
```

---

## 💡 Arquitetura & Destaques Técnicos

- **Validação Antecipada & Janelas Inteligentes:** Cálculo automático de tempo de conferência e disponibilidade por doca, tipo de veículo (toco, truck, carreta, bitrem) e categoria de mercadoria.
- **Passaporte Digital (PDFKit + QR Code):** Emissão de comprovante em PDF timbrado com QR Code para leitura óptica na guarita e rastreio completo de *check-in*, entrada em doca e liberação.
- **Segurança & Validação Estrita:** Schemas tipados com **Zod 4**, proteção HTTP via **Helmet**, `express-rate-limit`, autenticação JWT/SSO OIDC e módulo dedicado de conformidade LGPD.
- **Pipeline Automatizado de Ingestão (Python):** Rotina diária com Pandas + LibreOffice Headless normalizando e consolidando planilhas de entradas de 4 unidades comerciais.

---

[← Voltar ao Perfil](../README.md)
