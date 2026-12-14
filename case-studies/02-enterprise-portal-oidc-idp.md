# Case Study 02 — Corporate Portal & OIDC Identity Provider (IdP)

> **Categoria:** Identity & Access Management (IAM) · RH 4.0 · Criptografia · Compliance LGPD  
> **Stack:** `Next.js 16 (App Router)` · `TypeScript` · `Drizzle ORM` · `MySQL 8` · `Jose (RS256)` · `SimpleWebAuthn (FIDO2)` · `Anthropic SDK` · `Vitest`

---

## 🎯 Problema de Negócio

Unificar autenticação, governança de pessoas e compliance em um único hub corporativo capaz de atender centenas de colaboradores (inclusive em modo autoatendimento/totem na loja) e federar identidade para mais de 8 aplicações internas satélites.

---

## 🏗️ Arquitetura de Federação OIDC & Módulos

```mermaid
sequenceDiagram
    participant U as Colaborador
    participant App as App Satélite (RP)
    participant IdP as Portal OIDC IdP (Next.js 16)
    participant DB as MySQL 8 (Drizzle)

    U->>App: Acessa aplicação corporativa
    App->>IdP: Redirect /sso/authorize (PKCE code_challenge)
    U->>IdP: Autentica (Passkey FIDO2 / Senha + Turnstile)
    IdP->>DB: Valida sessão e grava auditoria (Hash Chain SHA-256)
    IdP->>App: Callback com authorization_code (TTL 60s)
    App->>IdP: POST /sso/token (code + code_verifier + client_secret)
    IdP-->>App: ID Token JWT assinado com chave privada RSA (RS256)
    App->>IdP: Valida assinatura via /.well-known/jwks.json
```

---

## 💡 Desafios de Engenharia & Soluções

1. **Identity Provider OpenID Connect (OIDC IdP) Próprio:**
   - Implementação completa de autorização com **PKCE (RFC 7636)**, emissão de ID Tokens assinados em **RS256** (`jose`) e publicação dinâmica de chaves públicas em `/.well-known/jwks.json`.
   - Autenticação sem senha com **Passkeys / FIDO2 WebAuthn** (`@simplewebauthn/server` e `@simplewebauthn/browser`), proteção anti-bot via **Cloudflare Turnstile** e cabeçalhos **Content Security Policy (CSP)**.
2. **Auditoria Forense Imutável & Criptografia LGPD:**
   - **Hash Chain SHA-256** encadeada na tabela de auditoria com verificador de integridade para detectar qualquer adulteração retroativa de logs.
   - Anexos e evidências do **Canal de Denúncias** criptografados em repouso com **AES-256-GCM**, com suporte a fallback de chaves para rotação segura sem indisponibilidade.
   - Módulo **DSAR LGPD** para direitos dos titulares e rotina agendada de **expurgo automático de currículos após 12 meses**.
3. **Modo Totem / Autoatendimento (QR/NFC + Cupom Térmico):**
   - Interface fullscreen sem rolagem em blocos, teclado QWERTY virtual, autenticação por crachá QR/NFC ou PIN de 6 dígitos, timer de sessão e assinatura digital com emissão de comprovante térmico.
4. **Sincronização ERP de Folha & Motor Analítico com IA:**
   - Sincronização automatizada de contratos, cargos, rubricas e competências reais de holerites.
   - **Hub Analítico IA** com mapeamento oficial de códigos de folha, análise multi-meses e *entity linker* para consultas gerenciais em linguagem natural.
5. **Integrações Corporativas & Qualidade Contínua:**
   - Assinatura eletrônica de documentos e férias via **ClickSign API v3**, calendários via **Microsoft Graph (Outlook)** e **Google Calendar**, Web Push (VAPID), editor rico Tiptap e pipeline de CI com **Vitest** e `tsc --noEmit` no build.

---

[← Voltar ao Perfil](../README.md)
