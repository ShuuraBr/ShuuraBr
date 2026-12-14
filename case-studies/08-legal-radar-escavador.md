> [← Voltar ao Perfil Principal](../README.md) · **Documentação Técnica Sanitizada (Portfólio — Código em Repositório Privado)**

# ⚖️ ESCAVADOR — Monitoramento Jurídico & Diários Oficiais

> **Objetiva Atacadista da Construção**  
> **Subdomínio Oficial:** [`juridico.example.com`](https://juridico.example.com) / [`escavador.example.com`](https://escavador.example.com)  
> **Porta Local:** `3004`  
> **Status:** Produção / Ativo  

---

## 📌 1. Visão Geral & Propósito

O **ESCAVADOR** é a plataforma de inteligência e segurança jurídica da **Objetiva Atacadista da Construção**. O sistema monitora de forma automatizada e contínua publicações em todos os **Diários Oficiais da União e dos Estados (DJEs)** e processos judiciais nos Tribunais de Justiça (TJs), Tribunais Regionais do Trabalho (TRTs), Tribunais Regionais Federais (TRFs) e instâncias superiores (STJ/STF).

### Principais Objetivos:
* **Prevenção de Revelia e Perda de Prazos**: Detecção imediata de novas intimações, citações e publicações envolvendo os CNPJs e filiais da Objetiva Atacadista.
* **Monitoramento de Fornecedores e Parceiros**: Consulta de risco e certidões cíveis e trabalhistas de parceiros comerciais antes da celebração de contratos vultosos.
* **Alertas Automáticos Multicanal**: Notificação em tempo real por e-mail e mensageria para os advogados internos e a Diretoria sempre que houver movimentação relevante.
* **Auditoria de Passivo Jurídico**: Relatórios analíticos de processos em andamento, polo passivo/ativo, valores das causas e provisionamento financeiro.

---

## ⚙️ 2. Como Funciona

### Fluxo de Captura e Processamento:
1. **Robô de Polling & Consumo da API V2 do Escavador**:
   - O worker agendado (`escavador_client.py` ou `server.js`) realiza chamadas autenticadas via Bearer Token na API Oficial do Escavador.
   - Consulta diária por menções aos termos cadastrados (CNPJ principal, filiais e sócios) em diários oficiais e termos processuais.
2. **Normalização & Deduplicação de Dados**:
   - Cada movimentação ou citação é higienizada, categorizada e submetida a cálculo de hash SHA-256 para prevenir duplicação de alertas.
3. **Persistência em Banco Híbrido**:
   - Armazenamento transacional no MySQL na nuvem Hostinger, com cache de contingência e histórico indexado em SQLite local (`escavador_local.db`).
4. **Disparo de Alertas & Notificações**:
   - Ao detectar movimentação de risco (ex: designação de audiência, sentença ou despacho de penhora), o serviço `notifications.js` despacha e-mail prioritário formatado em layout executivo.
5. **Interface de Consulta**:
   - Painel web responsivo para pesquisa rápida por número de processo CNJ, tribunal, data ou palavra-chave com timeline visual das movimentações.

---

## 💻 3. Tecnologias & Linguagens

| Camada | Tecnologia | Detalhes |
| :--- | :--- | :--- |
| **Backend Primário** | Node.js (Express `^5.3.0`) | Porta `3004`, pooling `mysql2` (`^3.24.6`), `node-cron` (`^4.6.0`), `cors` (`^2.8.6`) |
| **Backend de Dados (Python)**| Python 3.11+ / **FastAPI `0.165.0`** | `server.py`, `uvicorn 0.54.0`, `pydantic 2.14.3`, `a2wsgi 1.10.10`, `passenger_wsgi.py` |
| **Consumo de API Externa** | Escavador API V2 | RESTful JSON, busca em diários oficiais e processos CNJ (`escavador_client.py`) |
| **Banco de Dados** | MySQL 8.0 & SQLite (`sql.js ^1.17.0`) | `mysql2` em produção e SQLite em cache/contingência local |
| **Notificações Multicanal**| Nodemailer `^10.6.0` + DuoTalk WhatsApp | E-mails timbrados, relatório semanal via Cron e webhooks WhatsApp |
| **Segurança & LGPD** | JWT (`jsonwebtoken ^9.0.3` / `pyjwt 2.15.1`) | Sanitização XSS, SSO OIDC com Portal, `cryptography 50.0.2` e dossiê `.lgpd/` |
| **Hospedagem / Gateway** | Hostinger Cloud / Passenger | Suporte dual (Node.js ou Python ASGI/WSGI via `a2wsgi`) |

---

## 📁 4. Estrutura de Diretórios

```plaintext
ESCAVADOR/
├── .lgpd/                    # Governança e conformidade LGPD/ANPD
├── public/                   # Frontend estático (HTML, CSS e JavaScript com sanitização XSS)
├── __pycache__/              # Bytecode compilado do Python
├── .env.example              # Modelo de variáveis de ambiente
├── analyze_openapi.py        # Inspetor da especificação OpenAPI do Escavador
├── database.py               # Camada de persistência Python (SQLite/MySQL)
├── db.js                     # Camada de conexão e queries Node.js com MySQL
├── escavador_client.py       # Wrapper de integração com a API V2 do Escavador
├── escavador_local.db        # Banco SQLite de cache offline
├── escavador_openapi.json    # Schema completo da API Escavador
├── generate_escavador_report.py # Gerador de relatórios executivos em DOCX/PDF
├── notifications.js          # Sistema de disparo de alertas de prazos por e-mail
├── package.json              # Dependências do runtime Node.js
├── passenger_wsgi.py         # Entry point para servidores Python na Hostinger
├── README.md                 # Este documento
├── requirements.txt          # Dependências do runtime Python
├── run_app.bat               # Launcher rápido para ambiente local Windows
├── schema.sql                # DDL das tabelas (processos, movimentacoes, alertas)
├── server.js                 # Servidor HTTP Express 5 da aplicação (Node.js)
├── server.py                 # Servidor HTTP FastAPI/Uvicorn alternativo (Python)
└── test_escavador.py         # Testes de integração de busca e resposta
```

---

## 🔐 5. Variáveis de Ambiente & Configuração

| Variável | Descrição | Exemplo |
| :--- | :--- | :--- |
| `PORT` | Porta de escuta da aplicação | `3004` |
| `ESCAVADOR_API_KEY` | Token Bearer da API V2 do Escavador | `eyJ...` |
| `DB_HOST` | Host do banco de dados MySQL | `localhost` *(injetado no servidor)* |
| `DB_USER` | Usuário do banco | `seu_usuario_mysql` |
| `DB_PASSWORD` | Senha do banco | *(Injetada no servidor)* |
| `DB_NAME` | Nome do banco | `seu_banco_mysql` |
| `NOTIFY_EMAIL` | E-mail dos advogados destinatários | `juridico@example.com` |
| `DUOTALK_API_URL` | Endpoint de disparo WhatsApp (DuoTalk) | `https://api.duotalk.com.br/v1/message/send` |
| `CRON_RELATORIO_SEMANAL` | Agendamento Cron do relatório semanal | `0 8 * * 1` |
| `SMTP_HOST` | Servidor SMTP | `smtp.hostinger.com` |
| `SMTP_USER` | Conta de envio | `notificacoes@example.com` |
| `SMTP_PASS` | Senha SMTP | *(Injetada no servidor)* |

---

## 🚀 6. Instalação & Execução Local

### Execução via Node.js (Servidor Padrão):
```bash
# 1. Entrar na pasta
cd "./escavador"

# 2. Instalar dependências
npm install

# 3. Iniciar o servidor na porta 3004
node server.js
```

### Execução do Módulo de Extração Python:
```bash
# 1. Instalar dependências Python
pip install -r requirements.txt

# 2. Executar script de testes ou cliente
python escavador_client.py
```

---

## 🌐 7. Publicação na Hostinger

* **Subdomínios:** `https://juridico.example.com` e `https://escavador.example.com`
* **Ambiente:** Node.js 20 LTS ou CloudLinux Python WSGI com certificado SSL Let's Encrypt ativo.

---

> 🔒 *Este documento é a versão sanitizada para portfólio técnico. Credenciais, endereços reais de infraestrutura e código-fonte proprietário permanecem em repositório privado sob NDA e conformidade LGPD.*

[← Voltar ao Perfil Principal](../README.md)
