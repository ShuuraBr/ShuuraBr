> [← Voltar ao Perfil Principal](../README.md) · **Documentação Técnica Sanitizada (Portfólio — Código em Repositório Privado)**

# Experiência Objetiva — Plataforma de Pesquisa de Satisfação & NPS

> **Plataforma web corporativa de coleta contínua, análise em tempo real e inteligência de experiência do cliente (NPS/CSAT) da Objetiva Atacadista da Construção.**

[![Status](https://img.shields.io/badge/Status-Produção%20Ativa-00965E?style=flat-square)](https://experiencia.example.com)
[![Subdomínio](https://img.shields.io/badge/Subdomínio-experiencia.example.com-0E2E9B?style=flat-square)](https://experiencia.example.com)
[![Node.js](https://img.shields.io/badge/Node.js-20.x%20%7C%2022.x-339933?style=flat-square&logo=node.js)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-5.3.0-000000?style=flat-square&logo=express)](https://expressjs.com)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql)](https://mysql.com)
[![LGPD](https://img.shields.io/badge/Conformidade-LGPD%20%26%20ANPD-0E2E9B?style=flat-square)](#)

---

## 1. Visão Geral & Propósito

O **Experiência Objetiva** é o sistema central de medição da qualidade do atendimento e satisfação do cliente da **Objetiva Atacadista da Construção**. 

A solução disponibiliza totens digitais e QR Codes nos balcões, caixas e frotas de entrega, permitindo que clientes (tanto do atacado quanto do varejo) avaliem com extrema agilidade sua jornada de compra — desde a recepção pelo vendedor até o recebimento dos materiais pesados na obra.

### Principais Objetivos de Negócio:
1. **Medição Contínua em Tempo Real**: Coleta instantânea de notas de 1 a 5 estrelas e feedbacks estruturados em todos os pontos de contato (touchpoints).
2. **Ranking & Meritocracia de Atendimento**: Avaliação nominal por vendedor, operador de caixa, equipe de logística e expedição, permitindo premiações internas e bonificação por qualidade.
3. **Detecção Imediata de Atrito**: Sinalização rápida de clientes detratores (notas 1 e 2) com encaminhamento para a equipe de SAC/Pós-Venda.
4. **Conformidade LGPD**: Anonimato preferencial do cliente com consentimento voluntário em caso de identificação (nome, telefone e e-mail).

---

## 2. Como Funciona a Aplicação

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                             JORNADA DO CLIENTE                                   │
└──────────────────────────────────────────────────────────────────────────────────┘
   [QR Code no Caixa / Balcão]  ──>  [Totem Digital ou Smartphone]
                                               │
                                               ▼
                              [GET /setor/:slug ou /geral]
                                               │
                                               ▼
                     ┌──────────────────────────────────────────────────┐
                     │ 1. Seleção do Vendedor / Atendente (se aplicável)│
                     │ 2. Escala Likert de Satisfação (1 a 5 estrelas)  │
                     │ 3. Critérios Específicos do Setor                │
                     │ 4. Comentário Aberto / Feedback                  │
                     │ 5. Dados Opcionais (Nome, Telefone, LGPD)        │
                     └──────────────────────────────────────────────────┘
                                               │
                                               ▼ [POST /api/survey]
┌──────────────────────────────────────────────────────────────────────────────────┐
│                           BACKEND & PERSISTÊNCIA                                 │
└──────────────────────────────────────────────────────────────────────────────────┘
                                               │
                ┌──────────────────────────────┴──────────────────────────────┐
                ▼                                                             ▼
     [Validação de Sessão / Token]                                [Persistência MySQL2]
     [Detecção de Fraude / IP Guard]                              [Tabelas: responses, ]
                │                                                 [employee_ratings,   ]
                ▼                                                 [sector_scores]
     [Alerta Imediato para Detratores (SAC)]
                                               │
                                               ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│                       PAINEL DE GESTÃO EXECUTIVA (/gestao)                       │
└──────────────────────────────────────────────────────────────────────────────────┘
    - Média Geral Ponderada (CSAT / NPS)
    - Ranking Geral de Vendedores & Atendentes
    - Distribuição de Perguntas por Setor
    - Nuvem de Comentários Críticos & Elogios
    - Exportação Sanitizada em CSV / Excel
    - Autenticação Unificada via SSO Portal OIDC ou Credenciais Seguras
```

### Setores Monitorados:
A aplicação possui sementes estruturadas para 11 setores corporativos:
* **Geral**: Avaliação rápida de satisfação global da unidade.
* **Comercial — Vendas**: Cordialidade, conhecimento técnico, empenho do vendedor (com seleção nominal do colaborador).
* **Comercial — Compras**: Agilidade, atendimento a fornecedores e soluções.
* **Comercial — Caixa**: Rapidez no faturamento, atendimento e conferência.
* **Expedição — Interna**: Balcão de retirada na loja, tempo de separação e organização.
* **Expedição — Externa**: Pátio/Filial Park Sul, carregamento de caminhões e conferência de peso/peças.
* **Logística & Entrega**: Pontualidade, integridade dos materiais e cordialidade dos motoristas/ajudantes na obra.
* **SAC & Pós-Venda**: Resolução de trocas, devoluções, garantias e chamados.

---

## 3. Tecnologias, Linguagens & Versões

| Componente | Tecnologia | Versão | Função no Ecossistema |
| :--- | :--- | :--- | :--- |
| **Runtime** | Node.js (ES Modules) | `>=20.x` | Motor assíncrono de alto desempenho |
| **Servidor HTTP** | Express.js | `^5.3.0` | Framework web rápido e minimalista |
| **Banco de Dados (Produção)** | MySQL 8.0 (`mysql2/promise`) | `^3.24.6` | Pool transacional e consultas analíticas |
| **Banco de Dados (Local)** | SQLite | Arquivo local | Fallback e ambiente de desenvolvimento isolado |
| **Autenticação SSO** | OIDC Client / Jose Adapter | Nativo | Single Sign-On integrado ao Portal Corporativo |
| **Segurança & Sessões** | Cookie-Parser + Crypto | `^1.4.7` / Nativo | Sessões seguras `HttpOnly`, `SameSite=Lax` |
| **Gráficos & Dashboards** | Chart.js | `^4.6.1` | Renderização de gráficos de linha, barras e radar |
| **Geração de QR Code** | QRCode | `^1.5.4` | Geração em lote e dinâmica de links de mesa e balcão |
| **Envio de Alertas** | Nodemailer | `^10.6.0` | Disparo de notificações de clientes insatisfeitos e 2FA |
| **Design & UI** | HTML5 Semântico + Vanilla JS + CSS3 | Custom | Interface ultra-responsiva otimizada para totens e celulares |

---

## 4. Estrutura de Diretórios Detalhada

```
EXPERIENCIA-WEB/
│
├── .claude/                             # Metadados e regras de assistência de IA
├── .lgpd/                               # Dossiê de conformidade técnica com LGPD/ANPD
├── data/                                # Diretório de dados e banco SQLite local
│   └── experiencia-objetiva.sqlite      # Base SQLite (quando DB_CLIENT=sqlite)
├── docs/                                # Documentação de negócio e manuais de totens
│
├── public/                              # Assets estáticos e interfaces client-side
│   ├── assets/                          # Logomarcas oficiais, ícones e vetores
│   ├── admin.html                       # Dashboard gerencial analítico (/gestao)
│   ├── admin.js                         # Lógica do painel gerencial, Chart.js e filtros
│   ├── app.js                           # Controladores compartilhados do cliente
│   ├── employees.html                   # Gestão de atendentes, vendedores e setores
│   ├── employees.js                     # CRUD de funcionários vinculados aos setores
│   ├── index.html                       # Portal de entrada e lista de setores para avaliação
│   ├── login.html                       # Tela de autenticação unificada / SSO
│   ├── login.js                         # Tratamento de autenticação, MFA e redirecionamentos
│   ├── styles.css                       # Design System oficial (Cores Objetiva, Poppins)
│   ├── survey.html                      # Formulário interativo de pesquisa (Mobile First)
│   ├── survey.js                        # Lógica da pesquisa, validação de etapas e envio
│   ├── users.html                       # Gestão de usuários administradores da plataforma
│   ├── users.js                         # Controle de permissões e trocas de senha
│   └── watermark.js                     # Marca d'água corporativa de segurança e auditoria
│
├── src/                                 # Código-fonte backend (ES Modules)
│   ├── db.js                            # Conexões MySQL/SQLite, migrations automáticas e queries
│   ├── server.js                        # Ponto de entrada Express 5, rotas de API e endpoints
│   ├── sso.js                           # Camada de integração OIDC com o Portal Corporativo
│   ├── sso-routes.js                    # Endpoints `/sso/login`, `/sso/callback`, `/sso/logout`
│   └── utils.js                         # Sanitização CSV, formatação numérica, slugs e datas
│
├── .env                                 # Variáveis de ambiente locais (ignorado no Git)
├── .gitignore                           # Proteção contra vazamento de segredos e node_modules
├── package.json                         # Declaração de dependências e scripts Node.js
├── package-lock.json                    # Trava determinística de versões
└── README.md                            # Este manual completo de engenharia e operação
```

---

## 5. Variáveis de Ambiente & Configuração

Em conformidade com a metodologia *12-Factor App* e as salvaguardas da Hostinger, as variáveis são injetadas nativamente no servidor sem necessidade de manter senhas em arquivos de texto.

| Variável | Tipo | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| `PORT` | Número | `3000` | Porta TCP onde o Express escuta as requisições |
| `NODE_ENV` | String | `production` | Ambiente de execução (`development` ou `production`) |
| `PUBLIC_BASE_URL` | URL | `https://experiencia.example.com` | URL canônica para geração correta dos QR Codes |
| `DB_CLIENT` | String | `mysql` | Seletor de banco de dados (`mysql` ou `sqlite`) |
| `DB_HOST` | String | `localhost` | Endereço do servidor MySQL na Hostinger |
| `DB_PORT` | Número | `3306` | Porta do servidor MySQL |
| `DB_USER` | String | — | Usuário com permissões na base de dados |
| `DB_PASSWORD` | String | — | Senha do usuário do banco |
| `DB_NAME` | String | — | Nome da base de dados MySQL |
| `DATABASE_URL` | URL | Opcional | String unificada `mysql://user:pass@host:3306/db` |
| `SSO_ISSUER_URL` | URL | `https://portal.example.com` | Provedor OIDC corporativo para Single Sign-On |
| `SSO_CLIENT_ID` | String | `experiencia-client` | Identificador do cliente registrado no Portal |
| `SSO_CLIENT_SECRET` | String | — | Chave secreta de autenticação do SSO |
| `ADMIN_EMAIL` | E-mail | `admin@example.com` | Fallback de administração caso a tabela de usuários esteja vazia |
| `ADMIN_PASSWORD` | String | — | Senha de contingência para o primeiro login |

---

## 6. Instalação & Execução Local

### Pré-requisitos:
* **Node.js**: Versão 20.x LTS ou superior.
* **NPM**: Versão 10.x ou superior.
* **MySQL 8.0** (ou utilize o SQLite padrão para desenvolvimento sem dependências).

### Passo a Passo:

```bash
# 1. Navegue até o diretório do projeto
cd "./experiencia-web"

# 2. Instale as dependências com lockfile estrito
npm install

# 3. Configure as variáveis de ambiente locais
cp .env.example .env

# 4. Inicie o servidor em modo de desenvolvimento (hot-reload nativo)
npm run dev

# 5. Para execução padrão de produção:
npm start
```

### Acessos Locais:
* **Página Inicial (Escolha de Setores)**: `http://localhost:3000/`
* **Pesquisa de Vendas (Exemplo)**: `http://localhost:3000/setor/comercial-vendas`
* **Painel Gerencial Administrativo**: `http://localhost:3000/gestao`
* **Gerenciamento de Colaboradores**: `http://localhost:3000/employees.html`
* **Healthcheck do Sistema**: `http://localhost:3000/health`

---

## 7. Produção, Deploy & Infraestrutura Hostinger

* **Subdomínio Oficial**: [`https://experiencia.example.com`](https://experiencia.example.com)
* **Arquitetura de Hospedagem**: Hostinger Cloud / VPS Node.js Application Manager gerenciado via Phusion Passenger e Nginx Reverse Proxy.
* **Inicialização Automatizada**: As tabelas do banco de dados e as sementes de setores (`SECTOR_SEED`) são criadas automaticamente pelo `src/db.js` na primeira inicialização (`CREATE TABLE IF NOT EXISTS`).

### Diagnóstico de Saúde e Recuperação Rápida:
* Acesse `https://experiencia.example.com/health` para obter um diagnóstico JSON do status do processo, memória consumida e conexão ativa com o banco de dados MySQL.
* Se houver falha `503`, verifique no painel Hostinger se as credenciais do banco sofreram rotação e reinicie a aplicação Node.js pelo painel de controle.

---

> 🔒 *Este documento é a versão sanitizada para portfólio técnico. Credenciais, endereços reais de infraestrutura e código-fonte proprietário permanecem em repositório privado sob NDA e conformidade LGPD.*

[← Voltar ao Perfil Principal](../README.md)
