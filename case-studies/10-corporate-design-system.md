# 10 — Corporate Design System & FOCO Icon Studio

> **Categoria:** Design Systems · UI Governance · Zero-Dependency Architecture  
> **Stack:** `Node.js Native HTTP (0 dependencies)` · `HTML5 / CSS3 Tokens` · `Vanilla JS (ES6+)` · `Lucide (503 SVGs)` · `OIDC PKCE (RFC 7636)` · `PHP 8 Fallback`

---

## 🎯 Visão Geral & Problema Resolvido

Fonte única da verdade visual, de componentes e governança de marca para todos os sistemas corporativos. Elimina inconsistências de UI, paletas improvisadas e retrabalho de frontend entre múltiplos projetos web.

---

## 🏗️ Arquitetura Minimalista (Zero Dependencies)

```mermaid
flowchart LR
    UI["Design System SPA + FOCO Studio<br/>Brand Tokens · Component Kit · 503 SVGs"]
    PKCE["Browser Web Crypto API<br/>code_verifier + S256 code_challenge"]
    SRV["Node.js Native HTTP Server<br/>Zero npm dependencies · Token Proxy"]
    IDP["Corporate OIDC IdP<br/>Validação RS256"]

    UI --> PKCE --> SRV <--> IDP
```

---

## 💡 Arquitetura & Destaques Técnicos

- **Zero Dependências Externas em Produção:** Servidor escrito integralmente com módulos nativos do Node.js (`http`, `fs`, `path`, `fetch`), garantindo superfície mínima de ataque (*zero supply-chain CVEs*) e cold start instantâneo.
- **Catálogo de 503 Ícones SVG + FOCO Studio:** Busca instantânea em memória com cópia em 1 clique para SVG inline, HTML ou JSX, além de prototipação interativa de combinações de tokens.
- **Acessibilidade WCAG 2.1 AA:** Contraste validado para Light Mode e Dark Mode, variáveis CSS nativas e navegação completa por teclado.
- **Autenticação OIDC PKCE (RFC 7636):** Fluxo seguro de troca `authorization_code` server-to-server mantendo o `client_secret` protegido no backend (com adaptador fallback em PHP 8 para servidores LiteSpeed).

---

[← Voltar ao Perfil](../README.md)
