> [← Voltar ao Perfil Principal](../README.md) · **Documentação Técnica Sanitizada (Portfólio — Código em Repositório Privado)**

# Mapa Entregas — Rastreamento Logístico & Torre de Controle de Frotas

> **Plataforma web de inteligência geográfica, monitoramento de entregas em tempo real e torre de controle OTIF (On-Time In-Full) da Objetiva Atacadista da Construção.**

[![Status](https://img.shields.io/badge/Status-Produção%20Ativa-00965E?style=flat-square)](https://mapa.example.com)
[![Subdomínio](https://img.shields.io/badge/Subdomínio-mapa.example.com-0E2E9B?style=flat-square)](https://mapa.example.com)
[![Porta](https://img.shields.io/badge/Porta-3006-blueviolet?style=flat-square)](http://localhost:3006)
[![Node.js](https://img.shields.io/badge/Node.js-18.x%20%7C%2020.x-339933?style=flat-square&logo=node.js)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-5.3.0-000000?style=flat-square&logo=express)](https://expressjs.com)
[![MySQL](https://img.shields.io/badge/MySQL-8.0%20(Pool)-4479A1?style=flat-square&logo=mysql)](https://mysql.com)
[![Leaflet](https://img.shields.io/badge/Leaflet-1.9.4-199900?style=flat-square&logo=leaflet)](https://leafletjs.com)

---

## 1. Visão Geral & Propósito

O **Mapa Entregas** é o sistema de torre de controle operacional e logística reversa da **Objetiva Atacadista da Construção**. 

A aplicação consolida os dados de romaneios, pedidos expedidos e coordenadas de entrega de caminhões próprios e terceirizados em um mapa interativo de alta precisão. Com foco em pontualidade e satisfação do cliente final (obras, depósitos e construtoras), a plataforma monitora o indicador **OTIF** (*On-Time In-Full*), permitindo que a coordenação de logística visualize rotas ativas, atrasos potenciais, devoluções parciais e produtividade por motorista.

### Principais Objetivos de Negócio:
1. **Visibilidade Geográfica em Tempo Real**: Mapeamento de cada ponto de entrega por latitude e longitude em mapa vetorial interativo.
2. **Monitoramento de Indicadores Chave (KPIs)**:
   * Taxa de Sucesso e Pontualidade (OTIF %)
   * Volume Financeiro em Trânsito (Valor Total de Notas Fiscais)
   * Tonelagem e Carga Transportada (Peso Total em KG/Toneladas)
   * Taxa e Motivos de Devoluções de Mercadorias
3. **Meritocracia e Ranking da Frota**: Avaliação comparativa de motoristas por índice de assertividade, tempo de rota e volume entregue.
4. **Filtros Operacionais Dinâmicos**: Segmentação por períodos, regiões, cidades, bairros, placas de veículos e tipos de caminhão (toco, truck, carreta, fiorino).

---

## 2. Como Funciona a Aplicação

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                             FLUXO OPERACIONAL LOGÍSTICO                          │
└──────────────────────────────────────────────────────────────────────────────────┘
   [ERP / TMS / Faturamento] ──> [Banco de Dados MySQL Corporativo]
                                              │
               ┌──────────────────────────────┴──────────────────────────────┐
               ▼                                                             ▼
     [Tabelas Transacionais]                                      [Views de Inteligência]
     - Pedidos & Notas Fiscais                                    - vw_entregas_base
     - Romaneios de Expedição                                     - vw_kpis_dashboard
     - Coordenadas de Clientes                                    - vw_mapa_entregas
                                                                  - vw_ranking_motoristas
                                              │
                                              ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│                            BACKEND NODE.JS & EXPRESS                             │
└──────────────────────────────────────────────────────────────────────────────────┘
   [server.js (Porta 3006)]
         │
         ├── GET /dashboard/kpis        ──> Executa consulta em vw_kpis_dashboard
         ├── GET /dashboard/mapa        ──> Carrega coordenadas válidas de clientes
         ├── GET /dashboard/ranking     ──> Ordena motoristas por entregas e % OTIF
         ├── GET /dashboard/entregas    ──> Retorna até 5.000 registros para o grid
         ├── GET /dashboard/filtros     ──> Agrupa cidades, bairros, motoristas e placas
         └── GET /dashboard/health      ──> Testa conexão ativa do pool MySQL
                                              │
                                              ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│                          FRONTEND & LEAFLET ENGINE                               │
└──────────────────────────────────────────────────────────────────────────────────┘
   [public/index.html & script21.js]
         │
         ├── Leaflet.js + OpenStreetMap Tiles
         ├── Agrupamento de Marcadores (Clustering) por Zona de Entrega
         ├── Pins com Status Visual (Entregue: Verde, Pendente: Amarelo, Devolvido: Vermelho)
         ├── Popups detalhados com Pedido, Cliente, Motorista, Peso e NF
         └── Tabela Analítica inferior sincronizada com os filtros laterais
```

---

## 3. Tecnologias, Linguagens & Versões

| Componente | Tecnologia | Versão | Função na Aplicação |
| :--- | :--- | :--- | :--- |
| **Ambiente de Execução** | Node.js (CommonJS) | `>=18.x` / `20.x` | Runtime backend assíncrono e leve |
| **Framework HTTP** | Express.js | `^5.3.0` | Roteamento RESTful e middlewares |
| **Driver de Banco** | MySQL2 (`mysql2/promise`) | `^3.24.6` | Pool persistente com keep-alive e decimal numbers |
| **Segurança & LGPD** | Sanitização DOM XSS + `.lgpd/` | DevSecOps | Blindagem contra injeção DOM e conformidade ANPD |
| **Motor de Mapas** | Leaflet.js | `1.9.4` | Biblioteca client-side de mapas interativos |
| **Camada de Mapas** | OpenStreetMap (OSM) | Padrão | Servidor de tiles públicos de cartografia |
| **Variáveis de Ambiente**| Dotenv | `^16.4.5` | Injeção e isolamento de credenciais locais |
| **Tipografia & Estilo** | Work Sans / Open Sans + CSS3 | Custom | Interface sóbria, ergonômica e de alto contraste |

---

## 4. Estrutura de Diretórios Detalhada

```
MAPA-ENTREGAS/
│
├── .lgpd/                      # Políticas e conformidade com anonimização de dados
│
├── db/                         # Gerenciamento de conexões com o banco
│   └── connection.js           # Pool MySQL2 com keep-alive, reconexão e healthcheck
│
├── public/                     # Assets estáticos e interface do painel
│   ├── assets/                 # Favicon, ícones de caminhão e marcadores de mapa
│   ├── config.js               # Constantes globais do frontend
│   ├── index.html              # Layout com barra lateral, mapa central e tabela inferior
│   ├── script21.js             # Lógica de renderização Leaflet, filtros e eventos DOM
│   └── styles7.css             # Folha de estilos responsiva com tema escuro/claro
│
├── routes/                     # Endpoints da API REST
│   └── dashboard.js            # Rotas `/dashboard/*` (kpis, mapa, ranking, filtros)
│
├── services/                   # Camada de regras de negócio e consultas SQL
│   └── dashboardService.js     # Extração de métricas, ranking e serialização
│
├── sql/                        # Definição e referência das Views SQL corporativas
│   └── views-base.sql          # DDL de referência das views esperadas pelo sistema
│
├── .env.example                # Modelo de configuração de banco e porta
├── .gitignore                  # Regras de exclusão de arquivos temporários e .env
├── package.json                # Manifesto de dependências e scripts do Node.js
├── package-lock.json           # Travamento de versões das dependências
├── server.js                   # Ponto de entrada da aplicação e escuta na porta 3006
└── README.md                   # Este manual técnico de engenharia e operação
```

---

## 5. Estrutura das Views de Banco de Dados (`sql/views-base.sql`)

A aplicação consome 4 Views SQL de alto nível de abstração criadas na base corporativa:

1. **`vw_entregas_base`**:
   * Contém todas as notas fiscais e romaneios: `id`, `id_pedido`, `cliente`, `cidade`, `bairro`, `uf`, `motorista_objetiva`, `tipo_veiculo`, `placa_original`, `valor_nf`, `peso`, `data_entrega`, `hora_entrega`, `latitude`, `longitude`, `tipo_retorno`, `otif_flag`.
2. **`vw_kpis_dashboard`**:
   * Consolidação dos números agregados: `total_entregas`, `percentual_otif`, `total_devolucoes`, `valor_total_nf`, `peso_total`.
3. **`vw_mapa_entregas`**:
   * Projeção otimizada para o mapa (apenas registros com coordenadas válidas): `id_pedido`, `cliente`, `cidade`, `uf`, `motorista_objetiva`, `latitude`, `longitude`, `status_final`.
4. **`vw_ranking_motoristas`**:
   * Desempenho individual por condutor: `motorista`, `total_entregas`, `total_otif`, `total_devolucoes`, `valor_total_nf`, `peso_total`, `percentual_otif`, `veiculo`, `placa`.

---

## 6. Variáveis de Ambiente & Configuração

| Variável | Tipo | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| `PORT` | Número | `3006` | Porta local e de produção da aplicação |
| `NODE_ENV` | String | `production` | Ambiente de execução Node.js |
| `DB_HOST` | String | `localhost` | Endereço do host do banco de dados MySQL |
| `DB_PORT` | Número | `3306` | Porta TCP do serviço MySQL |
| `DB_USER` | String | — | Usuário com permissão de leitura nas views |
| `DB_PASSWORD` | String | — | Senha do usuário do banco de dados |
| `DB_NAME` | String | — | Nome da base de dados com as views logísticas |
| `DB_CONNECTION_LIMIT` | Número | `10` | Quantidade máxima de conexões simultâneas no pool |

---

## 7. Como Executar Localmente

### Passo a Passo:

```bash
# 1. Acesse o diretório do projeto
cd "./mapa-entregas"

# 2. Instale as dependências
npm install

# 3. Configure as credenciais no .env
cp .env.example .env

# 4. Inicie o servidor
npm start
```

### Acesso no Navegador:
* **Interface Principal**: `http://localhost:3006/`
* **Healthcheck do Banco**: `http://localhost:3006/dashboard/health`
* **JSON de KPIs**: `http://localhost:3006/dashboard/kpis`

---

## 8. Produção, Deploy & Infraestrutura Hostinger

* **Subdomínio de Produção**: [`https://mapa.example.com`](https://mapa.example.com)
* **Porta Interna de Processo**: `3006` (gerenciada via Passenger / Proxy reverso Nginx).
* **Diretriz de Segurança**: As coordenadas geográficas dos clientes são consumidas apenas por usuários autenticados da equipe de logística da Objetiva Atacadista.

---

> 🔒 *Este documento é a versão sanitizada para portfólio técnico. Credenciais, endereços reais de infraestrutura e código-fonte proprietário permanecem em repositório privado sob NDA e conformidade LGPD.*

[← Voltar ao Perfil Principal](../README.md)
