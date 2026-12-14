> [← Voltar ao Perfil Principal](../README.md) · **Documentação Técnica Sanitizada (Portfólio — Código em Repositório Privado)**

# 🎨 Design System & FOCO Studio — Objetiva Atacadista da Construção

> **Subdomínio Oficial:** [`design.example.com`](https://design.example.com)  
> **Versão:** `1.5.2` (SSO OIDC PKCE + Hardening DevSecOps — atualizado em 14/12/2026)  
> **Status:** Produção / Ativo (Zero Dependências Externas)  

---

## 📌 1. Visão Geral & Propósito

O **Design System & FOCO Studio** é a fonte única da verdade visual, de experiência de usuário (UI/UX) e identidade de marca de **todos os sistemas digitais da Objetiva Atacadista da Construção**. Ele unifica e padroniza as interfaces do Portal, Spektr RMM, Central Plan, DFC, Agendamento e Mapa de Entregas, eliminando telas desalinhadas, componentes duplicados e paletas de cores improvisadas.

### Recursos Centrais:
* **Brand Governance Oficial**: Diretrizes de aplicação de cores, logos verticais e horizontais, espaçamentos e hierarquia tipográfica.
* **Catálogo de 503 Ícones SVG**: Coleção completa de ícones Lucide vetorizados, otimizados e prontos para cópia em SVG ou código React/HTML com 1 clique.
* **Component Kit Pronto para Uso**: Botões primários, secundários e de perigo, inputs, selects, toggles, modais, cards de KPI, tabelas zebradas e banners.
* **FOCO Studio**: Ferramenta interativa embutida para prototipar telas, testar combinações de cores e validar componentes em tempo real antes de codificar.
* **Acessibilidade WCAG 2.1 AA**: Razão de contraste validada para todas as combinações de cores e foco navegável por teclado.
* **SSO OIDC PKCE Integrado**: Acesso corporativo protegido via login no Portal Central.

---

## 🎨 2. Paleta de Cores Oficial (Brand Tokens)

Todos os projetos do ecossistema devem utilizar estritamente os tokens abaixo:

| Nome do Token | Hexadecimal | RGB | Finalidade / Aplicação |
| :--- | :--- | :--- | :--- |
| **Azul Sólido** | `#0E2E9B` | `rgb(14, 46, 155)` | Cor primária institucional, botões de ação principal (CTA), links e destaques. |
| **Azul Escuro** | `#000928` | `rgb(0, 9, 40)` | Fundo Dark Mode, cabeçalhos de alta densidade e superfícies elevadas. |
| **Cinza Claro** | `#F2F5FF` | `rgb(242, 245, 255)` | Fundo Light Mode, cards neutros e áreas de respiro visual. |
| **Verde Operacional** | `#00965E` | `rgb(0, 150, 94)` | Subtítulo *"ATACADISTA DA CONSTRUÇÃO"*, indicadores de sucesso e status ativo. |
| **Vermelho Alerta** | `#DC2626` | `rgb(220, 38, 38)` | Ações destrutivas, falhas de validação, rupturas e erros críticos. |
| **Âmbar Atenção** | `#D97706` | `rgb(217, 119, 6)` | Alertas de prazo, pendências de aprovação e avisos preventivos. |

### Tipografia Corporativa:
* **Família:** `Poppins` (Google Fonts / WOFF2 local)
* **Pesos Utilizados:** `Regular (400)`, `Medium (500)`, `SemiBold (600)` e `Bold (700)`.

---

## ⚙️ 3. Como Funciona a Autenticação SSO (OIDC PKCE)

1. O usuário clica em **"Entrar com Portal"** na barra superior ou acessa protegido.
2. O navegador gera um `code_verifier` aleatório de 64 bytes e calcula o `code_challenge` SHA-256 base64url.
3. Redirecionamento para `https://portal.example.com/sso/authorize?client_id=design-system&...`.
4. O colaborador autoriza no Portal (com sessão unificada) e retorna para `sso-callback.html` com o `code` de uso único (TTL 60s).
5. O script aciona a rota server-to-server (`/api/sso` ou `server.js`) com o `client_secret` protegido no backend, validando o ID Token JWT (RS256) e liberando o acesso administrativo.

---

## 💻 4. Tecnologias & Linguagens

| Componente | Tecnologia | Detalhes |
| :--- | :--- | :--- |
| **Estrutura & Marcação**| HTML5 Semântico | Standalone + SPA Modular |
| **Estilização** | CSS3 Moderno / CSS Custom Properties | Variáveis CSS nativas (`--color-brand-blue`, etc.) |
| **Programação Cliente** | JavaScript Vanilla (ES6+) | Manipulação de DOM ultrarrápida sem overhead de frameworks |
| **Biblioteca de Ícones**| Lucide Icons | 503 SVGs inline normalizados |
| **Servidor de Suporte** | Node.js HTTP Nativo & PHP 8 | `server.js` (zero dependências externas, `http` nativo) e fallback `api/sso.php` para LiteSpeed |
| **Criptografia & Auth** | Web Crypto API + OIDC PKCE | RFC 7636 com tokens assinados RS256 + hardening do cliente SSO e helpers de segurança |

---

## 📁 5. Estrutura de Diretórios

```plaintext
Design System - Objetiva Atacadista/
├── api/                      # Endpoints de suporte PHP (fallback para LiteSpeed)
│   └── sso.php               # Troca de código OIDC no backend PHP
├── documentacao/             # Guias de engenharia e publicação
│   └── SSO_E_DEPLOY_HOSTINGER.md # Manual técnico passo a passo
├── previas/                  # Capturas de tela e mockups de componentes
├── recursos/                 # Logos oficiais (vetores SVG e PNG de alta resolução)
├── catalogo-icones.html      # Galeria com busca em tempo real dos 503 ícones
├── index.html                # Aplicação mestre do Design System & FOCO Studio
├── login.html                # Tela de autenticação e seleção de modo de acesso
├── package.json              # Dependências e scripts do servidor Node.js
├── server.js                 # Servidor local Node.js com rota proxy de SSO
└── sso-callback.html         # Receptor de callback do fluxo OIDC PKCE
```

---

## 🚀 6. Como Executar Localmente

### Opção A: Servidor Node.js
```bash
# 1. Entrar na pasta
cd "./design-system---objetiva-atacadista"

# 2. Iniciar o servidor
npm start

# Acesso: http://localhost:3000/
```

### Opção B: Servidor Estático Rápido (Python ou Live Server)
```bash
python -m http.server 8080
# Acesso: http://localhost:8080/index.html
```

---

## 🌐 7. Publicação na Hostinger

* **Subdomínio:** `https://design.example.com`
* **Diretório no Servidor:** `public_html/design/`
* **Deploy:** Sincronizado via Git pelo hPanel na branch `main`.
* **Variáveis de Servidor:**
  - `PORTAL_SSO_ISSUER`: `https://portal.example.com`
  - `SSO_CLIENT_ID`: `design-system`
  - `SSO_CLIENT_SECRET`: *(Chave emitida no cadastro de aplicações do Portal)*

---

> 🔒 *Este documento é a versão sanitizada para portfólio técnico. Credenciais, endereços reais de infraestrutura e código-fonte proprietário permanecem em repositório privado sob NDA e conformidade LGPD.*

[← Voltar ao Perfil Principal](../README.md)
