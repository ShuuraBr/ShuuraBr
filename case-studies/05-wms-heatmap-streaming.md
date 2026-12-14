# Case Study 05 — WMS Warehouse Heatmap & High-Volume Streaming

> **Categoria:** Logística WMS · Engenharia de Performance · Streaming de Dados  
> **Stack:** `PHP 8` · `MySQL 8 (PDO Unbuffered Queries)` · `Vanilla JavaScript` · `Flatpickr` · `OIDC SSO + 2FA OTP`

---

## 🎯 Problema de Negócio

Dar visibilidade visual imediata sobre gargalos de movimentação no Centro de Distribuição (picking e abastecimento), permitindo identificar corredores congestionados, produtos de curva A mal posicionados e endereços WMS ociosos sem depender de ferramentas caras de BI.

---

## 🏗️ Arquitetura de Streaming de Baixa Memória

```mermaid
flowchart LR
    WMS[("MySQL 8 WMS<br/>Endereços · Convocações · Abastecimento<br/>(Centenas de milhares de linhas)")]
    API["PHP 8 Streaming API<br/>MYSQL_ATTR_USE_BUFFERED_QUERY = false<br/>JSON Chunked Output"]
    SEC["Defense in Depth<br/>IP Guard · SSO OIDC · 2FA OTP"]
    UI["Mapa Térmico 2D/3D (Vanilla JS)<br/>Ruas × Prédios × Níveis × Aptos"]

    WMS -->|Row-by-row socket stream| API
    SEC --> API
    API -->|Chunked JSON| UI
```

---

## 💡 Desafios de Engenharia & Soluções

1. **Streaming de Milhões de Registros sem Estouro de RAM:**
   - Carregar consultas gigantes de histórico WMS em arrays PHP causava *Out-of-Memory* sob concorrência.
   - Solução: desativação do buffer PDO (`PDO::MYSQL_ATTR_USE_BUFFERED_QUERY = false`) combinada com serialização JSON manual em *chunks* e liberação imediata de cursores (`closeCursor()`), mantendo o consumo de memória praticamente constante (`O(1)`).
2. **Otimização de Índices Compostos:**
   - Criação de índices dedicados nas colunas de intervalo temporal (`Data_hora_insercao`, `Data_hora_cadastro`) e endereçamento físico (`Rua, Predio`), reduzindo drasticamente o tempo de filtragem por janela de datas.
3. **Defesa em Profundidade:**
   - Firewall de aplicação por whitelist de IPs corporativos (`ip-guard.php`), autenticação dual (SSO OIDC federado ao Portal + login local com 2FA OTP por e-mail via PHPMailer 7), sanitização DOM XSS e cabeçalhos HTTP de segurança.

---

[← Voltar ao Perfil](../README.md)
