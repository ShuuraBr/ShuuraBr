# 07 — Fleet OTIF Control Tower (Mapa de Entregas & Logística Outbound)

> **Categoria:** Logística Outbound · Georreferenciamento · Torre de Controle OTIF  
> **Stack:** `Node.js` · `Express 5.3` · `MySQL 8 (Analytical Views)` · `Leaflet 1.9` · `OpenStreetMap` · `Vanilla JS`

---

## 🎯 Visão Geral & Problema Resolvido

Torre de controle geográfica para monitoramento de frotas próprias e terceirizadas. Consolida romaneios, notas fiscais expedidas, peso transportado e coordenadas GPS em mapa vetorial interativo com foco no indicador **OTIF** (*On-Time In-Full*).

---

## 🏗️ Arquitetura de Consultas & Mapa

```mermaid
flowchart LR
    DB[("MySQL 8 Views<br/>vw_kpis_dashboard · vw_mapa_entregas<br/>vw_ranking_motoristas · vw_entregas_base")]
    API["Express 5 API<br/>Pool Keep-Alive · Promise.all Filters"]
    UI["Leaflet 1.9 + OpenStreetMap<br/>Clustering · Pins por Status · Ranking"]

    DB --> API --> UI
```

---

## 💡 Arquitetura & Destaques Técnicos

- **Views Analíticas Dedicadas:** Camada de abstração SQL separando projeções de KPIs globais, pontos georreferenciados válidos (`latitude`/`longitude`), base tabular paginada e ranking de produtividade por motorista.
- **Carregamento Paralelo de Filtros:** Regiões, cidades, bairros, motoristas, tipos de veículo e placas carregados em paralelo (`Promise.all`) para resposta instantânea na barra lateral.
- **Visualização Geográfica Leve:** Mapa **Leaflet + OpenStreetMap** com pins por status (Entregue, Pendente, Devolução), popups detalhados por pedido/NF/peso e tabela sincronizada com os filtros.
- **Hardening Frontend:** Sanitização DOM contra XSS e conformidade de privacidade LGPD para coordenadas de clientes.

---

[← Voltar ao Perfil](../README.md)
