> [← Voltar ao Perfil Principal](../README.md) · **Documentação Técnica Sanitizada (Portfólio — Código em Repositório Privado)**

# Portal Corporativo Objetiva — Flagship ERP, RH & Provedor de Identidade (IdP)

> **Plataforma central de gestão de pessoas, governança corporativa, inteligência de RH e Provedor Central de Identidade (OIDC IdP) da Objetiva Atacadista da Construção.**

[![Status](https://img.shields.io/badge/Status-Produção%20Ativa-00965E?style=flat-square)](https://portal.example.com)
[![Subdomínio](https://img.shields.io/badge/Subdomínio-portal.example.com-0E2E9B?style=flat-square)](https://portal.example.com)
[![Next.js](https://img.shields.io/badge/Next.js-16.4.6%20(App%20Router)-000000?style=flat-square&logo=next.js)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-18.3.1-61DAFB?style=flat-square&logo=react)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.5.4-3178C6?style=flat-square&logo=typescript)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4.7-06B6D4?style=flat-square&logo=tailwindcss)](https://tailwindcss.com)
[![Drizzle ORM](https://img.shields.io/badge/Drizzle%20ORM-0.45.2-C5F74F?style=flat-square&logo=drizzle)](https://orm.drizzle.team)
[![MySQL](https://img.shields.io/badge/MySQL-8.0%20(mysql2%203.26)-4479A1?style=flat-square&logo=mysql)](https://mysql.com)
[![Passkeys FIDO2](https://img.shields.io/badge/FIDO2-WebAuthn%20Biometria-D9381E?style=flat-square)](#)
[![Testes](https://img.shields.io/badge/CI-Vitest%20(14%20Testes)-6E9F18?style=flat-square)](vitest.config.ts)
[![AI](https://img.shields.io/badge/IA-Anthropic%20Claude%20%2B%20Questor%20IA-6B4FBB?style=flat-square)](https://anthropic.com)

---

## 1. Visão Geral & Propósito

O **Portal Corporativo Objetiva** é o coração tecnológico e operacional da **Objetiva Atacadista da Construção**. 

Ele atua como o ponto focal único para os mais de 370 colaboradores da empresa e, simultaneamente, opera como o **Provedor Central de Identidade (Identity Provider - IdP OpenID Connect / OAuth2)** de todo o ecossistema de software da companhia.

### Principais Pilares da Plataforma:
1. **Provedor Central de Identidade (SSO / OIDC IdP)**: Autentica colaboradores e federa credenciais para todos os demais sistemas (Agendamento de Docas, Central Plan, Escavador Jurídico, Experiência do Cliente, Mapa de Calor WMS, Mapa de Entregas e Spektr RMM).
2. **Gestão Estratégica de Gente & Gestão (RH 4.0) & Questor IA**:
   * Sincronização automatizada com o ERP de folha **Questor** (contratos ativos, cargos, rubricas e competências reais de holerites).
   * **Questor Hub & Questor IA**: Motor universal de métricas e rubricas, análise multi-meses com *entity linker*, mapeamento oficial de códigos Questor e filtragem de múltiplos status na interface e na IA analista.
   * **Modo Totem / Autoatendimento**: Interface fullscreen sem rolagem em blocos com leitura de crachá QR/NFC, PIN de 6 dígitos, teclado QWERTY virtual, alto contraste, timer fixo e assinatura digital com emissão de cupom térmico.
   * **Premiações**: Lançamentos segregados em 5 tabelas tipadas por frente operacional.
   * **Integrações Corporativas**: Assinatura eletrônica via **ClickSign API v3** (férias, contratos e termos), **Microsoft Outlook Graph API** e **Google Calendar**.
   * Matriz **Nine-Box**, **PDI**, ciclos de avaliação, treinamentos, admissão digital, atestados/SST e benefícios.
3. **Comunicação Interna & Canal de Ética Criptografado**:
   * Mural de notícias e comunicados com editor rico WYSIWYG (Tiptap).
   * Canal de denúncias independente com **criptografia AES-256-GCM** para fotos e anexos (suportando rotação segura de `LGPD_ENCRYPTION_KEY` com fallback na leitura).
4. **Segurança Máxima, Auditoria Forense & LGPD**:
   * Autenticação sem senha via **Passkeys / FIDO2 WebAuthn**, **Cloudflare Turnstile** contra bots no login e **Content Security Policy (CSP)** ativa.
   * **Auditoria com Hash Chain SHA-256** e verificador de integridade forense imutável.
   * **Módulo DSAR LGPD** (direitos dos titulares no perfil) e rotina/cron de **expurgo automático de currículos após 12 meses** (`npm run lgpd:expurgo-curriculos`).
   * **Qualidade Contínua (CI)**: Suíte **Vitest** com testes unitários, checagem estrita de TypeScript no build e pipeline GitHub Actions.

---

## 2. Arquitetura do Sistema & Federação OIDC

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                   PORTAL OBJETIVA — PROVEDOR DE IDENTIDADE (IdP)                 │
└──────────────────────────────────────────────────────────────────────────────────┘
   [Colaborador] ──> [Next.js 16 App Router]
                            │
               ┌────────────┴────────────┐
               ▼                         ▼
      [Login Tradicional]       [Biometria Passkeys]
      (E-mail + Bcrypt)         (FIDO2 / WebAuthn)
                            │
                            ▼
              [Servidor Central OIDC (Jose)]
    /.well-known/openid-configuration | /api/oidc/jwks.json
                            │
     ┌──────────────────────┼──────────────────────┐
     │ /api/oidc/authorize  │ /api/oidc/token      │ /api/oidc/userinfo
     │ (Authorization Code) │ (Troca por ID Token) │ (Claims do Usuário)
     └──────────────────────┼──────────────────────┘
                            │
                            ▼ [Tokens JWT Assinados com Chave Privada RSA]
┌──────────────────────────────────────────────────────────────────────────────────┐
│                 APLICAÇÕES SATÉLITES INTEGRADAS VIA SSO FEDERADO                 │
└──────────────────────────────────────────────────────────────────────────────────┘
   ├── AGENDAMENTO DE DOCAS       (agenda.example.com)
   ├── CENTRAL-PLAN DE VENDAS     (centralplan.example.com)
   ├── ESCAVADOR JURÍDICO         (juridico.example.com)
   ├── EXPERIÊNCIA DO CLIENTE     (experiencia.example.com)
   ├── MAPA DE CALOR WMS          (mapadecalor.example.com)
   ├── SPEKTR-RMM GESTÃO DE TI    (spektr.example.com)
   └── DESIGN SYSTEM CORPORATIVO  (design.example.com)
```

---

## 3. Módulos Funcionais do Portal

O portal está organizado em mais de 25 módulos de negócios dentro do App Router `src/app/(app)/`:

| Módulo | Caminho da Rota | Descrição e Recursos |
| :--- | :--- | :--- |
| **Dashboard** | `/dashboard` | Painel executivo com headcount ativo, turnover, aniversariantes do mês e alertas de solicitações |
| **Colaboradores** | `/colaboradores` | Prontuário digital completo, gestão de dependentes, validação oficial de CPF e supervisão imediata |
| **Minha Área** | `/minha-area` | Autosserviço do colaborador: consulta de holerites em PDF, saldo de férias e solicitações ao RH |
| **Documentos** | `/documentos` | Repositório corporativo, contratos assinados e upload de comprovantes |
| **Gente & Gestão** | `/gente-e-gestao` | Planejamento estratégico de RH, horas extras, análise de proventos e absenteísmo |
| **Nine-Box** | `/nine-box` | Matriz 3x3 de mapeamento de sucessão, retenção de talentos e meritocracia |
| **PDI** | `/pdi` | Planos de Desenvolvimento Individual com metas, prazos e acompanhamento de mentores |
| **Ciclos & Avaliações** | `/ciclos`, `/perguntas`| Criação e disparo de ciclos de avaliação de desempenho 360°, 180° e autoavaliação |
| **Cargos & Departamentos**| `/cargos`, `/departamentos`| Catálogo oficial sincronizado com o Questor, matriz de faixas salariais e organograma |
| **Benefícios** | `/beneficios` | Gestão de VR, VT, planos de saúde, seguro de vida e regras de elegibilidade |
| **Treinamentos** | `/treinamentos` | Universidade corporativa com trilhas de aprendizagem, vídeos e integrações de novos funcionários |
| **Blog & Mural** | `/blog` | Portal de notícias internas com editor WYSIWYG Tiptap (suporte a vídeos, imagens e formatação) |
| **Canal de Denúncias** | `/canal-de-denuncias` | Linha ética anônima com chave de protocolo criptografada e painel de apuração neutra |
| **Vagas & R&S** | `/vagas`, `/candidaturas`| Recrutamento interno e banco de talentos externo |
| **Sistemas & SSO** | `/sistemas`, `/sso` | Gestão de aplicações autorizadas, cadastro de Client IDs e auditoria de tokens OIDC |
| **Auditoria & LGPD** | `/auditoria`, `/aceite-lgpd` | Trilha forense imutável de logs, termos de consentimento e conformidade ANPD |

---

## 4. Tecnologias, Linguagens & Versões

| Componente | Tecnologia | Versão | Função |
| :--- | :--- | :--- | :--- |
| **Framework Fullstack** | Next.js (App Router) | `16.4.6` | Renderização híbrida SSR/SSG, Server Actions e API routes |
| **Linguagem** | TypeScript | `5.5.4` | Tipagem estática rigorosa ponta a ponta |
| **Biblioteca de UI** | React | `18.3.1` | Renderização declarativa de interfaces interativas |
| **Estilização** | Tailwind CSS + Autoprefixer | `3.4.7` | Design System com a paleta oficial da Objetiva Atacadista |
| **Componentes Acessíveis**| Radix UI Dialog / Primitives | `^1.2.0` | Modais acessíveis compatíveis com WCAG |
| **ORM & Database** | Drizzle ORM | `^0.45.2` | Mapeamento relacional type-safe com zero overhead |
| **Driver MySQL** | MySQL2 | `^3.26.0` | Driver MySQL 100% puro JavaScript (ideal para Hostinger) |
| **Tokens & OIDC** | Jose | `5.6.3` | Assinatura e verificação de JWTs com RS256 e HS256 |
| **Biometria & Passkeys** | SimpleWebAuthn | `^14.0.3` | Implementação de autenticação passwordless FIDO2 |
| **Inteligência Artificial**| Anthropic Claude SDK | `^0.116.0` | Assistente inteligente para triagem de currículos e redação |
| **Editor de Texto** | Tiptap Editor | `^3.31.3` | Editor WYSIWYG com extensões ricas para o blog corporativo |
| **Geração de PDF** | PDFKit | `^0.20.2` | Geração dinâmica de holerites e relatórios em alta resolução |
| **Planilhas Excel** | SheetJS (`xlsx`) | `0.20.3` | Importação e exportação de dados analíticos de RH |
| **Notificações Push** | Web-Push | `^3.6.7` | Disparo de alertas em segundo plano para celulares e desktops |
| **Ícones** | Lucide React | `^0.408.0` | Mais de 500 ícones vetoriais modernos |
| **Testes & CI** | Vitest + GitHub Actions | `vitest.config.ts` | 14 testes unitários + typecheck automático em pipeline |
| **Assinatura & Bots** | ClickSign v3 + Turnstile | Produção | Assinatura eletrônica de documentos e proteção anti-bot |

---

## 5. Estrutura de Diretórios Detalhada

```
PORTAL/
│
├── .claude/                    # Diretivas de engenharia e agentes de IA
├── .lgpd/                      # Políticas de privacidade, mapeamento de dados (ROPA)
├── data/                       # Arquivos de suporte e caches locais
├── docs/                       # Documentação técnica executiva da Diretoria
├── drizzle/                    # Migrations SQL geradas pelo Drizzle Kit
├── public/                     # Assets públicos, ícones PWA, logos e uploads locais
│   ├── assets/                 # Logotipos da Objetiva Atacadista e ícones da marca
│   └── uploads/                # Armazenamento de fotos de perfil e documentos
│
├── scripts/                    # Scripts utilitários de manutenção e migração
│   ├── gerar-relatorios-noturno.ts  # Batch noturno para geração de métricas consolidadas
│   └── smoke-test.ts           # Teste de fumaça da integridade do banco de dados
│
├── src/                        # Código-fonte principal da aplicação
│   ├── app/                    # Next.js App Router
│   │   ├── (app)/              # Rotas protegidas (com layout corporativo e sidebar)
│   │   ├── aceite-lgpd/        # Termo de consentimento obrigatório no primeiro acesso
│   │   ├── api/                # API REST e endpoints OIDC
│   │   │   ├── auth/           # Login, logout, refresh token e Outlook/Google callbacks
│   │   │   ├── webauthn/       # Registro e autenticação biométrica Passkeys FIDO2
│   │   │   ├── questor/        # Integração direta com Questor SYN ERP & holerites
│   │   │   ├── questor-hub/    # Motor analítico multi-meses e IA de folha/rubricas
│   │   │   ├── totem/          # Endpoints de autoatendimento (QR/NFC, PIN 6 dígitos, cupom)
│   │   │   ├── auditoria/      # Logs com Hash Chain SHA-256 e verificador de integridade
│   │   │   ├── denuncias/      # Canal de ética com anexos criptografados AES-256-GCM
│   │   │   ├── admissao-publica/ & admissoes/ # Esteira de admissão digital
│   │   │   ├── atestados/ & sst/ # Gestão de atestados médicos e saúde ocupacional
│   │   │   ├── assistente/     # Assistente corporativo Anthropic Claude
│   │   │   ├── cron/           # Rotinas agendadas (relatórios noturnos, expurgo LGPD)
│   │   │   └── webhooks/       # Webhooks ClickSign v3 e integrações externas
│   │   ├── login/              # Tela principal de autenticação corporativa
│   │   ├── esqueci-senha/      # Fluxo de recuperação de senha via e-mail seguro
│   │   ├── trocar-senha/       # Troca obrigatória no primeiro login
│   │   ├── globals.css         # Importações do Tailwind CSS e fontes oficiais
│   │   └── layout.tsx          # Root layout com providers de notificação e tema
│   │
│   ├── components/             # Biblioteca de componentes modulares reutilizáveis
│   │   ├── Sidebar.tsx         # Menu lateral responsivo com badges de novidades
│   │   ├── Navbar.tsx          # Barra superior com notificações, perfil e troca de tema
│   │   └── ColaboradorForm.tsx # Formulário unificado de cadastro de colaboradores
│   │
│   └── lib/                    # Camada de lógica compartilhada, banco e segurança
│       ├── auth.ts             # Geração de JWT, validação de sessões e cookies HttpOnly
│       ├── passkeys.ts         # Handlers de registro e autenticação FIDO2 WebAuthn
│       ├── questor.ts          # Motor de sincronização com o banco do ERP Questor
│       ├── db/                 # Configuração do Drizzle ORM
│       │   ├── schema.ts       # Definição type-safe de todas as tabelas e relações
│       │   ├── index.ts        # Instância singleton do client Drizzle + MySQL2
│       │   └── migrate.ts      # Script de execução de migrations durante o build
│       └── queries/            # Consultas otimizadas com cache para o dashboard
│
├── drizzle.config.ts           # Configuração do Drizzle Kit para geração de migrations
├── next.config.js              # Otimizações de compilação Webpack, imagens e headers
├── package.json                # Manifesto de dependências e scripts NPM
├── tailwind.config.ts          # Paleta oficial Objetiva (Azul #0E2E9B, Verde #00965E)
├── tsconfig.json               # Configurações do compilador TypeScript
└── README.md                   # Este manual oficial de arquitetura e operação
```

---

## 6. Variáveis de Ambiente & Configuração

Em produção na Hostinger, as variáveis são injetadas no Application Manager do Node.js:

| Variável | Tipo | Padrão / Exemplo | Descrição |
| :--- | :--- | :--- | :--- |
| `PORT` | Número | `3000` | Porta local e de proxy do Next.js |
| `NODE_ENV` | String | `production` | Modo de execução do Next.js |
| `DATABASE_URL` | URL | `mysql://user:pass@host:3306/db` | Conexão principal com o banco MySQL 8.0 |
| `JWT_SECRET` | String | Segredo forte (min 64 chars) | Chave simétrica para assinatura de cookies de sessão |
| `OIDC_PRIVATE_KEY_PEM` | String | Chave RSA 2048-bit PEM | Chave privada assimétrica para emissão de ID Tokens OIDC |
| `OIDC_PUBLIC_KEY_PEM` | String | Chave RSA 2048-bit PEM | Chave pública exposta no endpoint `/.well-known/jwks.json` |
| `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` | String | 32 bytes base64 | Chave fixa para estabilidade de Server Actions entre deploys |
| `ANTHROPIC_API_KEY` | String | `<SUA_CHAVE_API>` | Chave de integração com Claude para módulos de IA |
| `NEXT_PUBLIC_APP_URL` | URL | `https://portal.example.com` | URL canônica pública do portal |
| `SMTP_HOST` | String | `smtp.hostinger.com` | Host de e-mail corporativo para comunicados e senhas |
| `SMTP_PORT` | Número | `465` | Porta segura do servidor SMTP |
| `SMTP_USER` | E-mail | `portal@example.com` | Conta remetente das mensagens |
| `SMTP_PASS` | String | — | Senha da caixa de e-mail corporativa |
| `VAPID_PUBLIC_KEY` | String | Chave pública Web Push | Chave para inscrição de notificações no navegador |
| `VAPID_PRIVATE_KEY` | String | Chave privada Web Push | Chave para disparo seguro de mensagens push |

---

## 7. Instalação & Comandos de Execução

### Pré-requisitos:
* **Node.js**: Versão 20.x ou superior.
* **NPM**: Versão 10.x ou superior.
* **MySQL**: Instância 8.0 acessível.

### Passo a Passo:

```bash
# 1. Acesse o diretório do Portal
cd "./portal"

# 2. Instale as dependências
npm install

# 3. Configure o arquivo .env
cp .env.example .env

# 4. Execute as migrations no banco de dados
npm run db:migrate

# 5. Opcional: Popule com dados iniciais de desenvolvimento
npm run db:seed

# 6. Inicie em modo de desenvolvimento
npm run dev

# 7. Validação de tipos e testes unitários (Vitest):
npm run typecheck
npm test

# 8. Rotinas operacionais e LGPD:
npm run relatorios:noturno
npm run lgpd:expurgo-curriculos

# 9. Compilação para produção:
npm run build
npm start
```

---

## 8. Produção, Deploy & Infraestrutura Hostinger

* **Subdomínio de Produção**: [`https://portal.example.com`](https://portal.example.com)
* **Pipeline de Deploy Automatizado**:
  1. A Hostinger detecta o commit na branch `main`.
  2. Executa o script `prebuild` (`tsx src/lib/db/migrate.ts`), aplicando novas tabelas e colunas no MySQL sem indisponibilidade.
  3. Executa o `build` do Next.js via Webpack otimizado.
  4. O Phusion Passenger recarrega o processo Node.js mantendo conexões ativas.
* **Diretriz de Conformidade Hostinger**: Utilização exclusiva de bibliotecas 100% JavaScript (como `mysql2`), evitando falhas de compilação nativa em ambientes compartilhados.

---

> 🔒 *Este documento é a versão sanitizada para portfólio técnico. Credenciais, endereços reais de infraestrutura e código-fonte proprietário permanecem em repositório privado sob NDA e conformidade LGPD.*

[← Voltar ao Perfil Principal](../README.md)
