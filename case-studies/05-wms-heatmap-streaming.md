> [← Voltar ao Perfil Principal](../README.md) · **Documentação Técnica Sanitizada (Portfólio — Código em Repositório Privado)**

# Mapa de Calor WMS — Inteligência de Armazenagem & Posições BLOCO CENTRAL

> **Aplicação web analítica de alta performance para visualização de densidade logística, picking (convocações) e abastecimento de endereços WMS do Centro de Distribuição da Objetiva Atacadista da Construção.**

[![Status](https://img.shields.io/badge/Status-Produção%20Ativa-00965E?style=flat-square)](https://mapadecalor.example.com)
[![Subdomínio](https://img.shields.io/badge/Subdomínio-mapadecalor.example.com-0E2E9B?style=flat-square)](https://mapadecalor.example.com)
[![PHP](https://img.shields.io/badge/PHP-8.1%20%7C%208.2-777BB4?style=flat-square&logo=php)](https://www.php.net)
[![MySQL](https://img.shields.io/badge/MySQL-8.0%20(Unbuffered%20Stream)-4479A1?style=flat-square&logo=mysql)](https://mysql.com)
[![DevSecOps](https://img.shields.io/badge/Segurança-IP%20Guard%20%2B%20OTP%202FA-D9381E?style=flat-square)](#)
[![SSO](https://img.shields.io/badge/SSO-Portal%20OIDC%20%2F%20DUAL-0E2E9B?style=flat-square)](#)

---

## 1. Visão Geral & Propósito

O **Mapa de Calor WMS** é a ferramenta visual de engenharia logística e inteligência operacional da **Objetiva Atacadista da Construção**. 

O sistema renderiza graficamente o layout tridimensional do armazém central (**Bloco Central**), mapeando Ruas (corredores), Prédios (módulos de porta-paletes), Níveis (alturas de viga) e Apartamentos (posições de pallet e picking). Através do cruzamento contínuo das tabelas de WMS, o sistema gera gradientes térmicos (do azul/frio ao vermelho/quente) para indicar:
1. **Gargalos de Movimentação**: Ruas e módulos com excesso de tráfego de empilhadeiras e operadores.
2. **Curva ABC Física de Picking**: Identificação de produtos de altíssimo giro armazenados longe das docas ou em posições de difícil acesso.
3. **Equilíbrio de Abastecimento**: Monitoramento de transferências de pulmão para áreas de separação ativa.
4. **Auditoria de Endereços Ociosos**: Posições cadastradas sem movimentação ou com discrepâncias no WMS.

---

## 2. Como Funciona a Aplicação

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                      FLUXO DE DADOS & RENDERIZAÇÃO TÉRMICA                       │
└──────────────────────────────────────────────────────────────────────────────────┘
   [ERP / WMS Corporativo] ──> [Banco MySQL: <SEU_BANCO_WMS>]
                                        │
                                        ├── Enderecos (Rua, Prédio, Nível, Apto, Tipo)
                                        ├── Convocacoes (Picking, separação de pedidos)
                                        └── Abastecimento (Transferências de reposição)
                                        │
                                        ▼
   [Navegador / Operação Logística] ──> [GET /index.php]
                                        │
                         ┌──────────────┴──────────────┐
                         ▼                             ▼
                [Camada de Segurança]         [Autenticação DUAL]
                - IP Guard (Whitelist)        - SSO Portal OIDC (/sso.php)
                - Sessões HttpOnly            - E-mail + SHA-256 + 2FA OTP
                         │
                         ▼
             [POST /api.php?action=get_data]
                         │
    ┌────────────────────┴─────────────────────────────────────────┐
    │ PDO Unbuffered Query Streaming (`MYSQL_ATTR_USE_BUFFERED_QUERY = false`)
    │ Transmite milhões de registros via JSON Chunked sem estourar a memória RAM
    └──────────────────────────────────────────────────────────────┘
                         │
                         ▼
        [Frontend: script27.js & Canvas / Grid DOM]
        - Mapeamento dinâmico de coordenadas (Rua x Prédio x Nível x Apto)
        - Cálculo de densidade relativa por intervalo de datas (Flatpickr)
        - Renderização cromática:
            * Azul (#0E2E9B): Baixa densidade de movimentos
            * Amarelo / Laranja: Movimentação intermediária
            * Vermelho Intenso (#D9381E): Zona crítica / Hot Spot
        - Inspeção detalhada de cada posição ao clicar (histórico de produtos)
```

---

## 3. Tecnologias, Linguagens & Versões

| Componente | Tecnologia | Versão | Finalidade |
| :--- | :--- | :--- | :--- |
| **Linguagem Backend** | PHP | `8.1` / `8.2` | Processamento do backend, API e streaming de dados |
| **Banco de Dados** | MySQL | `8.0` | Armazenamento de endereços WMS, convocações e logs |
| **Driver de Conexão** | PHP PDO MySQL | Nativo | Execução com prepared statements e unbuffered streaming |
| **Disparo de E-mails / OTP** | PHPMailer | `7.0.2` (`lib/PHPMailer/src/`) | Envio transacional de códigos 2FA via SMTP Hostinger |
| **Single Sign-On (SSO)** | OIDC / OAuth2 Client | Nativo PHP | Integração federada ao Portal Corporativo da Objetiva |
| **Hardening & LGPD** | `security-helpers.js` / `lgpd-compliance.js` | DevSecOps | Proteção contra XSS, cabeçalhos HTTP seguros e privacidade |
| **Filtro de Calendário** | Flatpickr | `^4.6.13` | Seleção de intervalo de datas para análise histórica |
| **Frontend & Grid** | Vanilla JavaScript (`script27.js`) | ES6+ | Mapeamento 2D/3D dos racks, cálculo de cores e eventos |
| **Design & UI** | CSS3 + Poppins Font | Oficial | Identidade visual da marca (Azul #0E2E9B e Dark #000928) |

---

## 4. Estrutura de Diretórios Detalhada

```
MAPA DE CALOR HTML/
│
├── .claude/                    # Metadados e regras de assistência de IA
├── .lgpd/                      # Governança de conformidade e privacidade
├── assets/                     # Identidade visual (Favicon, logotipos Objetiva)
├── docs/                       # Manuais operacionais de WMS e diagramas
├── lib/                        # Bibliotecas PHP de terceiros
│   └── PHPMailer/              # Motor SMTP autônomo (sem necessidade de Composer)
│       └── src/                # Classes PHPMailer, SMTP e Exception
├── Relatorio_autom/            # Rotinas de relatórios automáticos e snapshots
│
├── .htaccess                   # Regras de rewrite, proteção de arquivos e cache
├── api.php                     # API central REST/JSON (login, 2FA, streaming de dados)
├── config.php                  # Configurações de banco, IPs liberados, SMTP e SSO
├── diagnostico.php             # Script de teste de conectividade e integridade do banco
├── index.html                  # Interface gráfica principal e layout dos porta-paletes
├── index.php                   # Ponto de entrada protegido com IP Guard e SSO redirect
├── ip-guard.php                # Firewall de aplicação por lista branca de IPs corporativos
├── lgpd-compliance.js          # Políticas e conformidade LGPD no cliente
├── script27.js                 # Motor visual client-side (interação com racks e cálculo de calor)
├── security-helpers.js         # Helpers de sanitização XSS e blindagem DOM
├── setup.sql                   # DDL das tabelas de usuários, logs e índices de performance
└── sso.php                     # Cliente de autenticação unificada integrado ao Portal
```

---

## 5. Variáveis de Ambiente & Configuração (`config.php`)

Diferente de aplicações Node.js, este projeto utiliza constantes protegidas no `config.php` e variáveis de servidor da Hostinger:

```php
// Conexão MySQL (use variáveis de ambiente no servidor)
define('DB_HOST',    'seu_host_mysql');
define('DB_USER',    'seu_usuario_mysql');
define('DB_PASS',    '********');
define('DB_NAME',    'seu_banco_mysql');
define('DB_CHARSET', 'utf8mb4');

// Segurança & Restrição de Acesso
define('ALLOWED_IPS',    'IP_CORPORATIVO_1,IP_CORPORATIVO_2');
define('SESSION_SECRET', 'GERAR_SEGREDO_ALEATORIO_FORTE');

// Disparo SMTP de Códigos 2FA
define('MAIL_HOST',      'smtp.hostinger.com');
define('MAIL_PORT',      465);
define('MAIL_SECURE',    'ssl');
define('MAIL_USER',      'no-reply@mapa.example.com');
define('MAIL_FROM_NAME', 'Mapa de Calor - Objetiva');

// Integração de SSO com o Portal
define('SSO_ISSUER',     'https://portal.example.com');
define('SSO_CLIENT_ID',  'mapa');
define('AUTH_MODE',      'DUAL'); // DUAL = Permite SSO ou Login Local com 2FA
```

---

## 6. Otimizações de Performance & Unbuffered Queries

O Centro de Distribuição gera centenas de milhares de linhas diárias de convocações e abastecimentos. Para evitar estouro de memória no PHP (`Allowed memory size exhausted`), a função `handleGetData()` em `api.php` adota duas técnicas de nível de engenharia sênior:

1. **`PDO::MYSQL_ATTR_USE_BUFFERED_QUERY = false`**: Desativa o buffer local do PHP, transmitindo as linhas diretamente do socket do MySQL para o cliente à medida que são lidas.
2. **Streaming JSON Manual**: O JSON é concatenado e enviado em chunks (`echo '{"enderecos":['...`), liberando os cursores após cada consulta.
3. **Índices de Cobertura (`setup.sql`)**:
   ```sql
   ALTER TABLE Convocacoes ADD INDEX idx_data_conv (Data_hora_insercao);
   ALTER TABLE Abastecimento ADD INDEX idx_data_abast (`Data/hora cadastro`);
   ALTER TABLE Enderecos ADD INDEX idx_rua_predio (Rua, Predio);
   ```

---

## 7. Como Executar Localmente

### Pré-requisitos:
* **PHP**: 8.1 ou 8.2 instalado com extensões `pdo_mysql`, `openssl`, `mbstring`.
* **Servidor Web**: Apache, Nginx ou o servidor embutido do PHP.
* **Acesso à Rede**: Liberação de IP no MySQL corporativo.

### Inicialização Rápida:
```bash
# 1. Navegue até a pasta da aplicação
cd "./mapa-de-calor-html"

# 2. Inicie o servidor interno do PHP na porta 8080
php -S localhost:8080

# 3. Acesse no navegador
http://localhost:8080/index.php
```

---

## 8. Produção, Deploy & Infraestrutura Hostinger

* **Subdomínio de Produção**: [`https://mapadecalor.example.com`](https://mapadecalor.example.com)
* **Servidor Web**: LiteSpeed Web Server com PHP 8.2 e cache de assets estáticos via `.htaccess`.
* **Diagnóstico de Conectividade**: Acesse `diagnostico.php` em ambiente controlado para validar latência e permissões da base MySQL.

---

> 🔒 *Este documento é a versão sanitizada para portfólio técnico. Credenciais, endereços reais de infraestrutura e código-fonte proprietário permanecem em repositório privado sob NDA e conformidade LGPD.*

[← Voltar ao Perfil Principal](../README.md)
