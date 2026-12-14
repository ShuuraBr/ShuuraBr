> [← Voltar ao Perfil Principal](../README.md) · **Documentação Técnica Sanitizada (Portfólio — Código em Repositório Privado)**

# 🚛 AGENDAMENTO — Sistema de Agendamento de Docas e Entregas

> **Objetiva Atacadista da Construção**  
> **Subdomínio Oficial:** [`agenda.example.com`](https://agenda.example.com)  
> **Porta Local:** `3000`  
> **Status:** Produção / Ativo  

---

## 📌 1. Visão Geral & Propósito

O **AGENDAMENTO** é o sistema central de gestão logística de pátio e docas da **Objetiva Atacadista da Construção**. Ele resolve o problema crítico de filas de caminhões, gargalos no recebimento de mercadorias, ociosidade de equipe de conferência e desencontro de notas fiscais entre transportadoras, fornecedores e o Centro de Distribuição (CD).

### Principais Benefícios:
* **Fim das Filas no Pátio**: Os fornecedores e transportadoras escolhem previamente o dia e a janela de horário (janela de agendamento) de acordo com a capacidade operacional de cada doca.
* **Validação Antecipada de Carga**: Upload e pré-validação de XML/DANFE de notas fiscais (NF-e) antes do caminhão sair da origem.
* **Comprovante Digital com QR Code**: O motorista apresenta um voucher em PDF ou na tela do celular para conferência imediata na guarita.
* **Visão Operacional em Tempo Real**: O time de logística acompanha a ocupação das docas, caminhões em trânsito, veículos em descarga e tempo médio de permanência.

---

## ⚙️ 2. Como Funciona

### Fluxo Operacional:
1. **Agendamento pelo Fornecedor / Transportadora**:
   - O transportador acessa o portal público (`/public`), informa CNPJ do fornecedor, número das notas fiscais, peso, volume e tipo de veículo (toco, truck, carreta, bi-trem).
   - O sistema calcula o tempo estimado de conferência e apresenta as janelas disponíveis nas docas habilitadas para aquela categoria de produto.
2. **Triagem & Aprovação Logística**:
   - A equipe interna do CD visualiza os agendamentos no painel administrativo (`admin.html`), valida as chaves de acesso da NF-e e aprova ou solicita reagendamento.
3. **Emissão de Passaporte de Entrada (Voucher QR Code)**:
   - Aprovado o agendamento, o sistema gera automaticamente um PDF timbrado contendo resumo da carga, doca designada e um QR Code criptográfico gerado via `qrcode` e `pdfkit`.
4. **Recepção na Portaria / Guarita**:
   - Na chegada, a portaria lê o QR Code com leitor óptico ou smartphone. O sistema registra o carimbo de data/hora de chegada (`check-in`), alterando o status para `EM_PATIO`.
5. **Chamada de Doca & Descarga**:
   - Quando a doca libera, o painel despacha o veículo (`EM_DESCARGA`). Finalizada a conferência, o conferente dá o aceite e o caminhão é liberado (`FINALIZADO`).

---

## 💻 3. Tecnologias & Linguagens

| Camada | Tecnologia | Versão / Detalhes |
| :--- | :--- | :--- |
| **Backend Runtime** | Node.js (ES Modules) | `>= 20.0.0` |
| **Framework HTTP** | Express.js | `^5.3.0` |
| **Banco de Dados** | MySQL 8.0 | Driver `mysql2` (`^3.24.6`) com Connection Pooling |
| **Validação de Schemas**| Zod | `^4.6.7` |
| **Segurança & Auth** | Helmet, Express-Rate-Limit, BCrypt, JWT | `helmet` (`^8.3.0`), `express-rate-limit` (`^7.5.1`), `jsonwebtoken` (`^9.0.3`), `bcryptjs` (`^2.4.3`) |
| **Geração de Documentos**| PDFKit & QRCode | `pdfkit` (`^0.20.2`), `qrcode` (`^1.5.4`) |
| **Notificações E-mail** | Nodemailer | `^10.6.0` (SMTP Hostinger + relatórios) |
| **Uploads de Arquivos** | Multer | `^2.5.0` (DANFEs, XMLs de NF-e e comprovantes) |
| **Automação de Entradas**| Python 3 + Pandas + LibreOffice | `tratando_tabelas/tratando.py` (conversão ODS→XLSX e sync Git diário das 4 lojas) |
| **Segurança & LGPD** | Helpers + Dossiê `.lgpd/` | `security-helpers.js`, `lgpd-compliance.js` e conformidade ANPD |
| **Frontend / Admin** | HTML5, Tailwind CSS, JavaScript Vanilla / Vite | Single Page Application em `backend/public` |
| **Hospedagem / Gateway**| Hostinger Cloud / LiteSpeed Passenger | Proxy reverso Node.js com injeção nativa de envs |

---

## 📁 4. Estrutura de Diretórios

```plaintext
AGENDAMENTO/
├── backend/
│   ├── data/                 # Arquivos temporários e bases de suporte
│   ├── database/             # Scripts SQL e migrações estruturais
│   ├── logs/                 # Logs de auditoria e execuções do Express
│   ├── public/               # Frontend público e administrativo
│   │   ├── admin.html        # Painel interno de controle de docas e pátio
│   │   ├── index.html        # Tela de autosserviço para transportadoras
│   │   ├── vite.config.js    # Configuração de build do bundle de UI
│   │   └── assets/           # CSS, imagens e scripts compilados
│   ├── src/
│   │   ├── config/           # Configuração de conexões (DB, SMTP, storage)
│   │   ├── middlewares/      # Rate-limiting, autenticação JWT, validação Zod
│   │   ├── modules/          # Regras de negócio modulares
│   │   ├── routes/           # Rotas da API REST
│   │   │   ├── agendamentos.js        # CRUD e ciclo de vida dos agendamentos
│   │   │   ├── auth.js                # Login, refresh e tokens de operadores
│   │   │   ├── cadastros.js           # Docas, transportadoras e fornecedores
│   │   │   ├── dashboard.js           # Métricas de ocupação e throughput
│   │   │   ├── public.js              # Endpoints públicos para transportador
│   │   │   ├── relatorio-entradas.js  # Relatórios analíticos de recepção
│   │   │   ├── relatorio-terceirizado.js # Métricas de terceiros
│   │   │   ├── sso.js                 # Integração OIDC com Portal Central
│   │   │   └── webhook.js             # Disparos de eventos e webhooks
│   │   ├── services/         # Notificações por e-mail, geração de PDF e QR Code
│   │   ├── utils/            # Formatadores de CNPJ/CPF, datas e cálculos
│   │   ├── app.js            # Montagem dos middlewares do Express
│   │   ├── seed.js           # População de docas iniciais e perfil admin
│   │   └── server.js         # Entry point do servidor HTTP
│   └── uploads/              # Armazenamento de anexos de notas e comprovantes
├── .lgpd/                    # Governança e conformidade LGPD/ANPD
├── docs/                     # Especificações de implantação na Hostinger
├── scripts/                  # Scripts operacionais e triggers
├── tratando_tabelas/         # Pipeline diário Python (ODS→XLSX das lojas: unidade_matriz, unidade_filial_1, unidade_filial_2, unidade_filial_3)
├── ecosystem.config.cjs      # Configuração PM2 / Passenger
├── lgpd-compliance.js        # Módulo de privacidade e retenção LGPD
├── security-helpers.js       # Helpers de sanitização e hardening HTTP
├── package.json              # Dependências e scripts raiz do projeto
└── server.js                 # Launcher unificado para o servidor
```

---

## 🔐 5. Variáveis de Ambiente & Configuração

Em conformidade com a política oficial **12-Factor App** da Objetiva Atacadista, as variáveis são injetadas diretamente pelo ambiente do servidor Hostinger (sem expor credenciais em arquivos de texto):

| Variável | Descrição | Exemplo / Padrão |
| :--- | :--- | :--- |
| `PORT` | Porta de escuta local do Express | `3000` |
| `FRONTEND_URL` | URL de origem autorizada para CORS | `https://agenda.example.com` |
| `DB_HOST` | Host do banco de dados MySQL | `localhost` |
| `DB_PORT` | Porta do MySQL | `3306` |
| `DB_USER` | Usuário do banco | `seu_usuario_mysql` |
| `DB_PASS` | Senha do banco | *(Injetada no servidor)* |
| `DB_NAME` | Nome do banco de dados | `seu_banco_mysql` |
| `JWT_SECRET` | Chave criptográfica para tokens de sessão | *(Chave segura SHA-256)* |
| `SMTP_HOST` | Servidor SMTP para disparo de comprovantes | `smtp.hostinger.com` |
| `SMTP_PORT` | Porta SMTP com TLS | `465` |
| `SMTP_USER` | Conta de disparo de notificações | `logistica@example.com` |
| `SMTP_PASS` | Senha da conta de disparo | *(Injetada no servidor)* |

---

## 🚀 6. Instalação & Execução Local

### Pré-requisitos:
* Node.js 20+ LTS instalado
* Banco de dados MySQL 8.0 rodando localmente

### Passo a Passo:
```bash
# 1. Entrar na pasta do projeto
cd "./agendamento"

# 2. Instalar dependências
npm install

# 3. Executar o servidor de desenvolvimento
npm run dev

# O servidor subirá na porta 3000:
# Acesso: http://localhost:3000/
# Admin:  http://localhost:3000/admin.html
```

---

## 🌐 7. Publicação & Infraestrutura de Produção

* **Domínio de Acesso**: `https://agenda.example.com`
* **Servidor**: Hostinger Cloud / LiteSpeed Web Server com Phusion Passenger.
* **Segurança Aplicada**:
  - `helmet`: Proteção contra Clickjacking, XSS e MIME-sniffing.
  - `express-rate-limit`: Limitação estrita de requisições por IP na rota pública para mitigar spam de reservas de horário.
  - Certificado SSL/TLS Let's Encrypt ativado na borda com HSTS ativado.

---

> 🔒 *Este documento é a versão sanitizada para portfólio técnico. Credenciais, endereços reais de infraestrutura e código-fonte proprietário permanecem em repositório privado sob NDA e conformidade LGPD.*

[← Voltar ao Perfil Principal](../README.md)
