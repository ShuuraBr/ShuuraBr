> [← Voltar ao Perfil Principal](../README.md) · **Documentação Técnica Sanitizada (Portfólio — Código em Repositório Privado)**

# DFC — Demonstrativo do Fluxo de Caixa & Tesouraria Executiva

> **Sistema web analítico e colaborativo em tempo real para controle de Fluxo de Caixa Direto, conciliação bancária, orçamento plurianual e governança financeira da Diretoria da Objetiva Atacadista da Construção.**

[![Status](https://img.shields.io/badge/Status-Produção%20Ativa-00965E?style=flat-square)](https://dfc.example.com)
[![Subdomínio](https://img.shields.io/badge/Subdomínio-dfc.example.com-0E2E9B?style=flat-square)](https://dfc.example.com)
[![Node.js](https://img.shields.io/badge/Node.js-18.x%20%7C%2020.x-339933?style=flat-square&logo=node.js)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-5.3.0-000000?style=flat-square&logo=express)](https://expressjs.com)
[![WebSocket](https://img.shields.io/badge/WebSocket-ws%208.23.0-black?style=flat-square)](https://github.com/websockets/ws)
[![MySQL](https://img.shields.io/badge/MySQL-8.0%20(Pool)-4479A1?style=flat-square&logo=mysql)](https://mysql.com)
[![SSO](https://img.shields.io/badge/SSO-Portal%20OIDC%20%2F%20DUAL-0E2E9B?style=flat-square)](#)

---

## 1. Visão Geral & Propósito

O **DFC Objetiva** é a plataforma financeira mais estratégica da **Objetiva Atacadista da Construção**. 

Ele consolida todas as entradas operacionais (vendas à vista, recebimento de cartões, liquidação de boletos faturados, repasses e operações bancárias) e saídas (fornecedores de cimento, aço, acabamentos, folha de pagamento, impostos e custos operacionais), gerando a visão consolidada do Demonstrativo de Fluxo de Caixa no método direto.

### Principais Objetivos de Negócio:
1. **Previsibilidade de Caixa (Rolling Forecast & DFC 2.0 / 2027)**: Visão histórica e projetada com detalhamento mensal, trimestral e anual, incluindo o novo módulo **DFC 2.0 / 2027** (`dfc-2027.html`) e auditoria automática de cargas em `dfc_analitica`.
2. **Colaboração em Tempo Real**: Anotações, justificativas de divergências e comentários atrelados a cada célula orçamentária (`Ano=YYYY, Mes=MM`), sincronizados instantaneamente entre a Controladoria e a Diretoria via WebSockets.
3. **Níveis Hierárquicos de Acesso (RBAC)**:
   * **Nível 1 (Diretoria & CFO)**: Acesso total, aprovação de verbas, visualização de saldos consolidados e auditoria.
   * **Nível 2 (Controladoria)**: Lançamento de previsões, conciliações e justificativas financeiras.
   * **Nível 3 (Operacional / Visualizador)**: Leitura restrita sem permissão de alteração de metas.
4. **Governança & Rastreabilidade**: Registro de auditoria em banco (`access_logs`, `comentarios_logs`) com marca d'água digital dinâmica em todas as telas com o e-mail e IP do operador conectado.

---

## 2. Como Funciona a Aplicação

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                             ARQUITETURA DFC OBJETIVA                             │
└──────────────────────────────────────────────────────────────────────────────────┘
   [Diretoria & Controladoria] ──> [Navegador Web / HTTPS]
                                          │
                                          ▼
   [Express HTTP + WebSocket Server (`server.js`)]
         │
         ├── Autenticação Híbrida (SSO OIDC Portal + Sessões HttpOnly)
         ├── Handlers de Conectividade Resiliente (Tratamento automático de falhas DB)
         │
         ├── Endpoints REST:
         │   ├── GET  /api/dfc/grid          ──> Carrega estrutura analítica de contas
         │   ├── POST /api/dfc/cell-update   ──> Salva previsão ou valor realizado
         │   ├── GET  /api/comentarios       ──> Histórico de anotações por célula
         │   ├── POST /api/comentarios       ──> Novo comentário na célula orçamentária
         │   └── GET  /health                ──> Status do processo e latência MySQL
         │
         └── Canal WebSocket (/ws):
             ├── wsAddClient(email, ws)
             ├── Transmissão bidirecional de eventos:
             │   * `comentario:new`         (Notifica administradores em tempo real)
             │   * `comentario:updated`     (Atualiza badge e modal sem recarregar tela)
             │   * `cell:locked`            (Evita edição simultânea na mesma célula)
                                          │
                                          ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│                            PERSISTÊNCIA & SEGURANÇA                              │
└──────────────────────────────────────────────────────────────────────────────────┘
   [MySQL 8.0 Pool (`db.js`)]
         │
         ├── Pool com reconexão automática e listener `SET time_zone = '-03:00'`
         ├── Tratamento cirúrgico de erros de conectividade (Retorno 503 padronizado)
         └── Tabelas de saldos bancários, planos de contas, comentários e acessos
```

---

## 3. Tecnologias, Linguagens & Versões

| Componente | Tecnologia | Versão | Função |
| :--- | :--- | :--- | :--- |
| **Runtime** | Node.js (CommonJS) | `>=18.x` / `20.x` | Motor de execução de backend assíncrono |
| **Framework Web** | Express.js | `^5.3.0` | Camada de rotas REST, middlewares e estáticos |
| **Comunicação Tempo Real** | `ws` (WebSockets nativo) | `^8.23.0` | Transmissão de eventos de colaboração e comentários |
| **Driver de Banco** | MySQL2 (`mysql2/promise`) | `^3.24.6` | Pool persistente com gerenciamento de conexões |
| **Notificações por E-mail** | Nodemailer | `^10.6.0` | Disparo de alertas de fechamento, auditoria de planos e queda de banco |
| **CORS & Segurança** | `cors` + Sanitização DOM XSS | `^2.8.6` / DevSecOps | Blindagem XSS, helpers de segurança e conformidade `.lgpd/` |
| **Single Sign-On (SSO)** | OIDC Client Adapter | Custom | Autenticação integrada ao Portal Corporativo da Objetiva |
| **Criptografia & Hashes** | Crypto (SHA-256) | Nativo Node | Hashing de senhas locais e integridade de sessões |
| **Frontend** | HTML5 + CSS3 + Vanilla JS | Custom | Planilha financeira interativa de alto desempenho |
| **Marca d'Água Forense** | `watermark.js` | Custom | Projeção sutil de e-mail e IP contra vazamentos |

---

## 4. Estrutura de Diretórios Detalhada

```
PROJETO 1 - DFC/
│
├── .claude/                    # Diretivas de assistência de IA
├── .lgpd/                      # Mapeamento de privacidade e conformidade de dados
├── docs/                       # Manuais de conciliação bancária e regras de negócio
│
├── public/                     # Assets públicos e interface da aplicação
│   ├── assets/                 # Favicon oficial e logotipos da Objetiva Atacadista
│   ├── dfc-2027.css            # Folha de estilos da interface plurianual 2027
│   ├── dfc-2027.html           # Tela corporativa do DFC 2027 com grade orçamentária
│   ├── dfc-2027.js             # Lógica client-side para projeções e fórmulas financeiras
│   ├── dfc-data-2027.js        # Estrutura de contas do plano financeiro 2027
│   ├── index.html              # Tela de entrada e painel financeiro principal
│   ├── script274.js            # Motor do grid financeiro, cálculos em memória e WebSocket
│   ├── styles158.css           # Estilização do grid, modais e barra de ferramentas
│   ├── utils.js                # Formatadores de moeda (BRL), percentuais e datas
│   └── watermark.js            # Injeção de marca d'água forense com dados da sessão
│
├── db.js                       # Configuração do pool MySQL2 com timezone e retry
├── server.js                   # Servidor central Express + WebSocket Server (3.100+ linhas)
├── sso.js                      # Validador de tokens e integração com o Portal IdP
├── sso-routes.js               # Rotas `/sso/login`, `/sso/callback`, `/sso/logout`
├── sso-session.js              # Gerenciador de cookies de sessão SSO criptografados
├── package.json                # Manifesto de pacotes e scripts
├── package-lock.json           # Travamento determinístico de dependências
└── README.md                   # Este manual técnico de engenharia e operação
```

---

## 5. Resiliência de Conexão com o Banco de Dados (`server.js`)

A tesouraria corporativa não pode sofrer com falhas silenciosas. O arquivo `server.js` implementa um interceptor dedicado para detecção de desconexões de rede (`isDbConnectivityError`):

* **Códigos Tratados**: `PROTOCOL_CONNECTION_LOST`, `ECONNREFUSED`, `ETIMEDOUT`, `EHOSTUNREACH`, `ENETUNREACH`, `ECONNRESET`, `ER_CON_COUNT_ERROR`, `ER_ACCESS_DENIED_ERROR`.
* **Comportamento**: Em vez de quebrar a aplicação com *crash* do Node.js, o servidor responde com código HTTP `503` estruturado (`DB_OFFLINE`), permitindo que a interface do cliente tente a reconexão automática em segundo plano sem perda de dados digitados.

---

## 6. Variáveis de Ambiente & Configuração

| Variável | Tipo | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| `PORT` | Número | `3000` | Porta onde o servidor Express e WebSocket escutam |
| `NODE_ENV` | String | `production` | Ambiente de execução (`production` ou `development`) |
| `DB_HOST` | String | `localhost` | Endereço do banco de dados MySQL |
| `DB_PORT` | Número | `3306` | Porta do serviço MySQL |
| `DB_USER` | String | — | Usuário com permissões no banco financeiro |
| `DB_PASSWORD` | String | — | Senha do usuário do banco |
| `DB_NAME` | String | — | Nome da base de dados do DFC |
| `SSO_ISSUER_URL` | URL | `https://portal.example.com` | Endereço do IdP OIDC do Portal |
| `SSO_CLIENT_ID` | String | `dfc-client` | Identificador do cliente OAuth |
| `SSO_CLIENT_SECRET` | String | — | Chave secreta de autenticação SSO |
| `LEGACY_HEADER_AUTH`| String | `on` | Suporte retrocompatível ao cabeçalho `x-user-email` |
| `SMTP_HOST` | String | `smtp.hostinger.com` | Host SMTP para alertas financeiros |
| `SMTP_PORT` | Número | `465` | Porta segura do servidor SMTP |
| `SMTP_USER` | E-mail | `dfc@example.com` | Remetente de e-mails transacionais |
| `SMTP_PASS` | String | — | Senha do e-mail |

---

## 7. Como Executar Localmente

### Passo a Passo:

```bash
# 1. Acesse o diretório do DFC
cd "./projeto-1---dfc"

# 2. Instale as dependências
npm install

# 3. Configure as credenciais locais no .env
cp .env.example .env

# 4. Inicie o servidor Express + WebSocket
npm start
```

### Acessos Locais:
* **Interface Principal**: `http://localhost:3000/`
* **Módulo DFC 2027**: `http://localhost:3000/dfc-2027.html`
* **Healthcheck do Sistema**: `http://localhost:3000/health`

---

## 8. Produção, Deploy & Infraestrutura Hostinger

* **Subdomínio de Produção**: [`https://dfc.example.com`](https://dfc.example.com)
* **Suporte a WebSocket no Proxy Reverso**: As requisições HTTP normais e os upgrades para `Connection: Upgrade` e `Upgrade: websocket` em `/ws` são roteados pelo servidor web para o processo Node.js interno.

---

> 🔒 *Este documento é a versão sanitizada para portfólio técnico. Credenciais, endereços reais de infraestrutura e código-fonte proprietário permanecem em repositório privado sob NDA e conformidade LGPD.*

[← Voltar ao Perfil Principal](../README.md)
