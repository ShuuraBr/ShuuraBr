# 09 — Customer Experience & NPS Platform (Experiência do Cliente)

> **Categoria:** Customer Experience (CX) · Pesquisa NPS/CSAT · Analytics Real-Time  
> **Stack:** `Node.js (ESM)` · `Express 5.3` · `MySQL 8` · `SQLite` · `Chart.js 4.6` · `QRCode` · `Nodemailer` · `OIDC SSO`

---

## 🎯 Visão Geral & Problema Resolvido

Plataforma omnichannel de medição contínua da satisfação do cliente (CSAT/NPS) distribuída via totens digitais e QR Codes individuais nos balcões, caixas, expedição e frotas de entrega — cobrindo 11 setores corporativos.

---

## 🏗️ Jornada de Coleta & Analytics

```mermaid
flowchart LR
    QR["QR Code / Totem no Ponto de Contato<br/>(11 Setores da Jornada)"]
    FORM["Pesquisa Mobile-First<br/>Escala 1–5 · Atendente · LGPD Opcional"]
    API["Express 5 + MySQL2<br/>Anti-Duplicidade · Auto-Schema"]
    DASH["Painel Gerencial (/gestao)<br/>Chart.js 4 · Ranking · CSV · Alertas SAC"]

    QR --> FORM --> API --> DASH
```

---

## 💡 Arquitetura & Destaques Técnicos

- **Geração Dinâmica de QR Codes por Touchpoint:** Cada setor/balcão recebe link canônico e QR Code gerado em tempo real (`qrcode`), permitindo rastrear com precisão onde ocorrem elogios ou gargalos.
- **Ranking Nominal & Meritocracia:** Vinculação opcional a colaboradores por setor para cálculo de médias ponderadas, distribuição por pergunta e ranking gerencial.
- **Detecção Rápida de Detratores:** Notas críticas (1 e 2) sinalizam imediatamente o SAC/Pós-Venda para tratativa ativa do cliente.
- **Privacy by Design (LGPD):** Anonimato preferencial por padrão com identificação estritamente voluntária, autenticação do painel via SSO OIDC + 2FA por e-mail e exportação CSV sanitizada contra *Formula Injection*.

---

[← Voltar ao Perfil](../README.md)
