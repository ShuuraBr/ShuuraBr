> [← Voltar ao Perfil Principal](../README.md) · **Documentação Técnica Sanitizada (Portfólio — Código em Repositório Privado)**

# 📊 CENTRAL-PLAN — Central de Planejamento e Demandas Operacionais

> **Objetiva Atacadista da Construção**  
> **Subdomínio Oficial:** [`centralplan.example.com`](https://centralplan.example.com)  
> **Porta Local:** `3005`  
> **Status:** Produção / Ativo (Atualizado em 14/12/2026)  

---

## 📌 1. Visão Geral & Propósito

O **CENTRAL-PLAN** é a plataforma corporativa de esteira de demandas, planejamento operacional, reposição de estoque e gestão de chamados táticos da **Objetiva Atacadista da Construção**. Ele centraliza requisições entre as lojas físicas, centros de distribuição e a diretoria, substituindo e-mails dispersos e planilhas paralelas por fluxos auditáveis com prazos (SLA), papéis de aprovação (RBAC) e relatórios executivos em papel timbrado.

### Principais Casos de Uso:
* **Requisição de Abastecimento e Transferência**: Solicitação estruturada de transferência de produtos entre matriz e filiais com conferência de rupturas.
* **Esteira de Gestão & Kanban**: Visualização em Kanban e timeline das demandas em triagem, análise de compras, cotação, separação e entrega, com coluna dedicada de Status em pílulas de alto contraste e modal executivo de detalhes do chamado.
* **Módulo NIP (Notificação Interna de Processos / Ocorrências)**: Aba dedicada (`/nip`) e formulário próprio (`/nip/solicitar`) com linha do tempo temporal, follow-up e escalonamento, busca, anexos PDF, acesso para perfis `ANALISTA` e `SUPERVISOR`, e exportação em **PDF A4 timbrado com marca d'água** em todas as páginas.
* **Assinatura de Consentimento sem Login (OTP E-mail)**: Fluxo de ciência/assinatura exclusiva do solicitante com validação por código OTP enviado por e-mail, sem exigir sessão ativa no sistema.
* **Blindagem RBAC Server-Side & Login 100% SSO**: Proteção via `proxy.ts` + cookie `JWT HttpOnly`, APIs protegidas, Matriz de SLA na home e acesso dedicado para a Diretoria Executiva com links diretos Gestão → Workspace.
* **Resiliência & UX Operacional**: Error Boundaries, suporte a **PWA offline (`sw.js`)**, colagem rápida de prints via `Ctrl+V` e cronômetro regressivo de SLA.

---

## ⚙️ 2. Como Funciona

### Módulos Principais:
1. **Portal de Solicitação (`/solicitar`)**:
   - O solicitante (gerente de loja ou encarregado) abre uma demanda indicando categoria (Estoque, Logística, Infraestrutura, Comercial), urgência, justificativa e anexos.
2. **Workspace Operacional (`/workspace`)**:
   - Visão em grade e timeline com filtros rápidos (Minhas Demandas, Urgentes, Aguardando Fornecedor).
   - O sistema calcula e exibe badges de alerta visual caso o SLA esteja próximo do vencimento.
3. **Painel de Gestão e Triagem (`/gestao`)**:
   - Os analistas de planejamento atribuem responsáveis, alteram status, registram pareceres técnicos e solicitam cotações.
4. **Cockpit de Indicadores (`/indicadores`)**:
   - Dashboards executivos com gráficos de tendência, volume de tickets por loja e modal detalhado de KPI (`KpiDetailModal.tsx`).
5. **Módulo NIP (`/nip` e `/nip/solicitar`)**:
   - Registro e acompanhamento de ocorrências com linha do tempo cronológica, anexos em PDF, busca, escalonamento de follow-up, assinatura de consentimento por OTP via e-mail e geração de dossiê PDF A4 timbrado com marca d'água.
6. **Autenticação 100% SSO OIDC & Blindagem RBAC (`proxy.ts`)**:
   - Validação server-side em `proxy.ts` com sessão `JWT HttpOnly`, controle granular por perfil (`DIRETORIA`, `SUPERVISOR`, `ANALISTA`, `SOLICITANTE`) e tokens RS256 emitidos pelo Portal Central.

---

## 💻 3. Tecnologias & Linguagens

| Camada | Tecnologia | Versão / Detalhes |
| :--- | :--- | :--- |
| **Framework Fullstack** | Next.js 16 (App Router) | `^16.4.6` com Webpack Bundler |
| **Biblioteca de UI** | React | `^18.3.1` |
| **Linguagem Principal** | TypeScript | `^5.7.2` (Tipagem estrita) |
| **Estilização & Design**| Tailwind CSS | `^3.4.16` (Paleta oficial Objetiva) |
| **ORM / Banco de Dados**| Drizzle ORM + MySQL2 | `drizzle-orm` (`^0.45.4`), `mysql2` (`^3.24.6`) |
| **Segurança & Tokens** | Jose | `^5.9.6` (Validação OIDC / JWT RS256/HS256) |
| **Ícones do Sistema** | Lucide React | `^0.468.0` |
| **Manipulação de Datas** | date-fns | `^4.4.0` |
| **Disparo de E-mails** | Nodemailer | `^10.6.0` (Templates HTML de alerta) |
| **Hospedagem / Gateway** | Hostinger Node.js / Passenger | Porta 3005 com TLS na borda |

---

## 📁 4. Estrutura de Diretórios

```plaintext
CENTRAL-PLAN/
├── public/                   # Favicons, logos e assets estáticos
├── scripts/                  # Scripts de manutenção e sincronização
├── src/
│   ├── app/                  # App Router do Next.js
│   │   ├── api/              # API Routes RESTful
│   │   │   ├── colaboradores/ # Consulta de colaboradores via base central
│   │   │   ├── email/         # Disparo de notificações de SLA
│   │   │   ├── sso/           # Troca de código de autorização OIDC
│   │   │   └── tickets/       # CRUD, comentários e histórico de demandas
│   │   ├── gestao/           # Tela de triagem e atribuição
│   │   ├── indicadores/      # Dashboards de performance e métricas
│   │   ├── login/            # Tela de autenticação (SSO Portal)
│   │   ├── nip/              # Módulo NIP (listagem, timeline, escalonamento e /nip/solicitar)
│   │   ├── portal/           # Visão consolidada para gerentes e diretoria
│   │   ├── solicitar/        # Formulário de abertura de chamados
│   │   ├── sso/callback/     # Handshake de retorno do Portal IdP
│   │   ├── workspace/        # Mesa de trabalho do operador
│   │   ├── globals.css       # Estilos globais e tokens de cores
│   │   ├── layout.tsx        # Layout mestre com fontes e providers
│   │   └── page.tsx          # Landing / Redirecionador autenticado
│   ├── components/           # Componentes modulares reutilizáveis
│   │   ├── AppShell.tsx      # Barra de navegação e frame principal
│   │   ├── AssinaturaModal.tsx # Coleta de assinatura digital na tela
│   │   ├── Header.tsx        # Topbar com perfil de usuário e notificações
│   │   ├── KpiDetailModal.tsx # Modal analítico de métricas
│   │   ├── PapelTimbradoDocumento.tsx # Renderizador de PDF timbrado
│   │   └── RoleContext.tsx   # Contexto React de papéis e permissões
│   └── lib/                  # Camada de serviços e banco de dados
│       ├── db/
│       │   ├── index.ts      # Instância do Drizzle ORM conectado ao MySQL
│       │   └── schema.ts     # Tabelas (tickets, status, logs, users)
│       ├── sso/
│       │   ├── adapter.ts    # Mapeamento de perfis Portal -> CentralPlan
│       │   └── service.ts    # Fluxo PKCE e validação de tokens
│       ├── date-utils.ts     # Formatadores de SLA e prazos úteis
│       ├── email.ts          # Disparos com templates em azul e verde Objetiva
│       └── types.ts          # Tipos TypeScript centrais
├── next.config.js            # Configuração do Next.js (Webpack & Rewrites)
├── package.json              # Dependências e scripts do projeto
├── tailwind.config.ts        # Configuração de temas e cores corporativas
└── tsconfig.json             # Configuração do compilador TypeScript
```

---

## 🔐 5. Variáveis de Ambiente & Configuração

No ambiente de produção da Hostinger (`.env.local` ou injeção nativa de servidor):

| Variável | Finalidade | Exemplo |
| :--- | :--- | :--- |
| `PORT` | Porta HTTP da aplicação | `3005` |
| `DATABASE_URL` | Conexão MySQL | `mysql://usuario:senha@localhost:3306/seu_usuario_ou_banco` |
| `PORTAL_SSO_ISSUER` | URL do Portal Central (IdP) | `https://portal.example.com` |
| `SSO_CLIENT_ID` | Identificador da aplicação no Portal | `central-plan` |
| `SSO_CLIENT_SECRET` | Chave secreta de troca de token | *(Segredo emitido pelo Portal)* |
| `NEXT_PUBLIC_APP_URL` | URL pública da Central Plan | `https://centralplan.example.com` |
| `SMTP_HOST` | Host SMTP para notificações | `smtp.hostinger.com` |
| `SMTP_PORT` | Porta SMTP segura | `465` |
| `SMTP_USER` | Usuário de envio de e-mails | `notificacoes@example.com` |
| `SMTP_PASS` | Senha da conta de e-mail | *(Injetada no servidor)* |

---

## 🚀 6. Instalação & Execução Local

```bash
# 1. Entrar na pasta do projeto
cd "./central-plan"

# 2. Instalar dependências
npm install

# 3. Rodar em ambiente de desenvolvimento (porta 3005)
npm run dev

# 4. Compilar para produção
npm run build
npm start
```

---

## 🌐 7. Publicação & Infraestrutura de Produção

* **URL:** `https://centralplan.example.com`
* **Servidor:** Hostinger Cloud / Node.js 22 LTS / Phusion Passenger.
* **Segurança:** Headers de proteção HTTP Strict-Transport-Security (HSTS), Content-Security-Policy (CSP) estrito e cookies HTTP-Only com flag `Secure`.

---

> 🔒 *Este documento é a versão sanitizada para portfólio técnico. Credenciais, endereços reais de infraestrutura e código-fonte proprietário permanecem em repositório privado sob NDA e conformidade LGPD.*

[← Voltar ao Perfil Principal](../README.md)
