<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0A1F44,100:00C2A3&height=230&section=header&text=Omini%20CRM&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=CRM%20Omnichannel%20para%20WhatsApp%20e%20Facebook%20Messenger&descAlignY=58&descSize=18"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&duration=3000&pause=900&color=00C2A3&center=true&vCenter=true&width=900&lines=Gest%C3%A3o+de+clientes+em+um+s%C3%B3+lugar;Campanhas+personalizadas+e+programadas;WhatsApp+Cloud+API+%7C+Facebook+Messenger;Angular+%7C+TypeScript+%7C+ASP.NET+Core;Consentimento%2C+seguran%C3%A7a+e+rastreabilidade"/>

<br>

[![Angular](https://img.shields.io/badge/Angular-Frontend-DD0031?style=for-the-badge&logo=angular&logoColor=white)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Language-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![SCSS](https://img.shields.io/badge/SCSS-Styles-CC6699?style=for-the-badge&logo=sass&logoColor=white)](https://sass-lang.com/)
[![.NET](https://img.shields.io/badge/ASP.NET_Core-API-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

<br>

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-00C2A3?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-0A1F44?style=flat-square)
![PRs](https://img.shields.io/badge/PRs-bem--vindos-00C2A3?style=flat-square)
![GitHub stars](https://img.shields.io/github/stars/capf01/omini-crm?style=flat-square)
![GitHub forks](https://img.shields.io/github/forks/capf01/omini-crm?style=flat-square)
![GitHub issues](https://img.shields.io/github/issues/capf01/omini-crm?style=flat-square)

</div>

---

# Omini CRM

O **Omini CRM** é uma plataforma de relacionamento com clientes criada para centralizar contatos, campanhas, conversas, permissões e indicadores em um único painel. O sistema foi idealizado para integrar canais como **WhatsApp Business Platform — Cloud API** e **Facebook Messenger**, permitindo que empresas organizem sua comunicação de forma profissional, segura e rastreável.

A aplicação será construída com arquitetura moderna, separando o frontend Angular, a API em ASP.NET Core e os serviços de mensageria. O projeto prioriza componentes reutilizáveis, acessibilidade, desempenho, segurança, controle de consentimento e conformidade com boas práticas de proteção de dados.

> **Importante:** o Omini CRM não utiliza automações não oficiais do WhatsApp Web. Os envios serão realizados somente por integrações oficiais, respeitando consentimento, modelos aprovados, janelas de atendimento e solicitações de saída.

---

## Visão do produto

O objetivo do Omini CRM é oferecer uma experiência simples para equipes que precisam gerenciar clientes e conversas em diferentes canais sem depender de várias ferramentas isoladas.

### Principais capacidades

- Cadastro, edição, importação e segmentação de contatos;
- registro de consentimento por canal;
- campanhas individuais, coletivas e programadas;
- personalização por variáveis, como `{{FirstName}}`;
- integração com WhatsApp Cloud API;
- integração com Facebook Messenger;
- caixa de entrada omnichannel;
- modelos de mensagens;
- acompanhamento de envio, entrega, leitura e resposta;
- bloqueio automático após solicitação de saída;
- dashboard com indicadores de desempenho;
- histórico completo do relacionamento;
- usuários, perfis e permissões;
- auditoria de ações realizadas no sistema.

---

## Demonstração visual

<div align="center">

> As imagens serão adicionadas após a implementação das primeiras telas.

| Login | Dashboard |
|---|---|
| `docs/screenshots/login.png` | `docs/screenshots/dashboard.png` |

| Contatos | Campanhas |
|---|---|
| `docs/screenshots/contacts.png` | `docs/screenshots/campaigns.png` |

</div>

---

## Arquitetura planejada

```mermaid
flowchart LR
    A[Angular Frontend] --> B[ASP.NET Core Web API]
    B --> C[(PostgreSQL)]
    B --> D[Serviço de Filas]
    D --> E[WhatsApp Cloud API]
    D --> F[Facebook Messenger API]
    E --> G[Webhooks Meta]
    F --> G
    G --> B
    B --> H[SignalR]
    H --> A
```

### Responsabilidades

| Camada | Responsabilidade |
|---|---|
| Angular | Interface, navegação, formulários, dashboards e experiência do usuário |
| ASP.NET Core | Regras de negócio, autenticação, campanhas e integração com a Meta |
| PostgreSQL | Persistência de contatos, mensagens, campanhas e consentimentos |
| Fila de processamento | Controle de envios, tentativas, agendamentos e falhas |
| Webhooks | Atualização de entrega, leitura, resposta e bloqueio |
| SignalR | Atualização do painel em tempo real |

---

## Stack planejada

### Frontend

- Angular com componentes standalone;
- TypeScript;
- SCSS;
- Angular Router;
- Reactive Forms;
- Angular Material;
- RxJS;
- Chart.js;
- SignalR Client;
- interceptadores HTTP;
- guards de autenticação e autorização;
- design responsivo;
- tema claro e escuro.

### Backend

- ASP.NET Core Web API;
- Entity Framework Core;
- PostgreSQL;
- JWT e refresh token;
- FluentValidation;
- Swagger/OpenAPI;
- Hangfire ou serviço equivalente para filas;
- SignalR;
- Docker;
- logs estruturados;
- testes automatizados.

### Integrações

- WhatsApp Business Platform — Cloud API;
- Facebook Messenger Platform;
- Meta Webhooks;
- importação de contatos por CSV e Excel;
- futura integração com e-mail.

---

## Módulos do frontend

```text
/login
/dashboard
/contacts
/contacts/new
/contacts/:id
/campaigns
/campaigns/new
/campaigns/:id
/inbox
/templates
/reports
/users
/settings
/settings/integrations
/settings/consent
```

### Dashboard

O painel inicial apresentará:

- total de contatos;
- contatos autorizados por canal;
- campanhas ativas;
- mensagens enviadas;
- taxa de entrega;
- taxa de leitura;
- taxa de resposta;
- mensagens com erro;
- pedidos de saída;
- desempenho por período.

### Contatos

- cadastro manual;
- importação por planilha;
- filtros e pesquisa;
- etiquetas;
- histórico;
- autorização por canal;
- origem do consentimento;
- bloqueio e opt-out;
- exportação de dados.

### Campanhas

- criação de campanha;
- seleção de canal;
- seleção de público;
- mensagem ou modelo;
- variáveis personalizadas;
- agendamento;
- pré-visualização;
- teste antes do envio;
- acompanhamento em tempo real;
- relatório final.

### Caixa de entrada

- conversas do WhatsApp;
- conversas do Messenger;
- filtros por canal;
- atribuição de atendente;
- histórico do cliente;
- resposta rápida;
- status da conversa;
- notas internas.

---

## Estrutura de pastas

```text
src/
├── app/
│   ├── core/
│   │   ├── auth/
│   │   ├── guards/
│   │   ├── interceptors/
│   │   ├── models/
│   │   ├── services/
│   │   └── tokens/
│   ├── layouts/
│   │   ├── auth-layout/
│   │   └── main-layout/
│   ├── shared/
│   │   ├── components/
│   │   ├── directives/
│   │   ├── pipes/
│   │   ├── validators/
│   │   └── utils/
│   ├── features/
│   │   ├── auth/
│   │   ├── dashboard/
│   │   ├── contacts/
│   │   ├── campaigns/
│   │   ├── inbox/
│   │   ├── templates/
│   │   ├── reports/
│   │   ├── users/
│   │   └── settings/
│   ├── app.config.ts
│   ├── app.routes.ts
│   └── app.component.ts
├── assets/
│   ├── icons/
│   ├── images/
│   └── styles/
├── environments/
└── styles.scss
```

---

## Pré-requisitos

Antes de executar o frontend, instale:

- Node.js;
- npm;
- Angular CLI;
- Git;
- Visual Studio Code ou outra IDE.

Verifique o ambiente:

```bash
node --version
npm --version
ng version
git --version
```

---

## Criação do projeto

```bash
ng new omini-crm --routing --style=scss
cd omini-crm
```

Durante a criação, recomenda-se:

```text
Standalone components: Yes
Routing: Yes
Stylesheet: SCSS
SSR/SSG: No na primeira versão
```

---

## Instalação

Clone o repositório:

```bash
git clone https://github.com/capf01/omini-crm.git
cd omini-crm
```

Instale as dependências:

```bash
npm install
```

Execute em ambiente de desenvolvimento:

```bash
ng serve
```

Abra no navegador:

```text
http://localhost:4200
```

---

## Scripts principais

```bash
npm start
npm run build
npm run watch
npm test
```

Com Angular CLI:

```bash
ng serve
ng build
ng test
ng lint
```

---

## Configuração de ambiente

O frontend deve armazenar somente configurações públicas da aplicação.

```typescript
export const environment = {
  production: false,
  apiUrl: 'https://localhost:7001/api',
  signalRUrl: 'https://localhost:7001/hubs/notifications'
};
```

### Nunca armazenar no frontend

- token do WhatsApp;
- token da Página do Facebook;
- App Secret da Meta;
- credenciais do banco de dados;
- chaves privadas;
- token JWT de serviço;
- segredos de webhook.

Essas informações deverão permanecer no backend ou em um gerenciador seguro de segredos.

---

## Variáveis de personalização

As mensagens poderão utilizar variáveis como:

```text
{{FirstName}}
{{FullName}}
{{Company}}
{{CampaignName}}
{{SupportPhone}}
```

Exemplo:

```text
Olá, {{FirstName}}! Tudo bem?

Aqui é o César. Estou com atendimento disponível e gostaria de apresentar as novidades dos nossos serviços.
```

O sistema deverá validar todas as variáveis antes de permitir o envio.

---

## Segurança e privacidade

O Omini CRM será desenvolvido com foco em segurança desde a concepção.

### Requisitos essenciais

- autenticação com JWT;
- refresh token;
- controle de acesso por perfil;
- proteção de rotas;
- validação no frontend e no backend;
- criptografia de dados sensíveis;
- armazenamento seguro de tokens;
- logs de auditoria;
- proteção contra duplicidade de envio;
- limitação de requisições;
- confirmação antes de campanhas;
- registro de consentimento;
- opt-out por canal;
- exclusão e anonimização de dados;
- conformidade com a LGPD.

### Política de mensagens

O sistema não deverá:

- enviar para contatos sem autorização;
- ignorar solicitações de saída;
- automatizar WhatsApp Web;
- utilizar números obtidos sem consentimento;
- enviar conteúdo enganoso;
- ocultar a identidade do remetente;
- expor dados de clientes.

---

## Fluxo de consentimento

```mermaid
flowchart TD
    A[Contato cadastrado] --> B{Possui consentimento?}
    B -- Não --> C[Não incluir em campanhas]
    B -- Sim --> D[Registrar canal, data e origem]
    D --> E[Permitir envio]
    E --> F{Cliente pediu para sair?}
    F -- Não --> G[Manter contato ativo]
    F -- Sim --> H[Desativar consentimento]
    H --> I[Bloquear novos envios]
```

---

## Status de mensagens

```text
PENDING
SCHEDULED
PROCESSING
SENT
DELIVERED
READ
REPLIED
FAILED
CANCELED
OPTED_OUT
```

---

## Identidade visual

### Cores principais

```text
Navy Blue: #0A1F44
Bright Teal: #00C2A3
Background: #F5F7FA
Text: #1F2937
Success: #16A34A
Warning: #F59E0B
Danger: #DC2626
```

### Direção visual

- layout moderno;
- navegação lateral;
- cards com indicadores;
- ícones minimalistas;
- tabelas responsivas;
- formulários objetivos;
- estados visuais claros;
- acessibilidade;
- tema claro e escuro.

---

## Roadmap

### Fase 1 — Fundação do frontend

- [ ] Criar projeto Angular;
- [ ] configurar SCSS global;
- [ ] configurar Angular Material;
- [ ] criar identidade visual;
- [ ] criar layout de autenticação;
- [ ] criar layout principal;
- [ ] implementar sidebar;
- [ ] implementar header;
- [ ] configurar rotas;
- [ ] configurar guards;
- [ ] configurar interceptador HTTP.

### Fase 2 — Módulos essenciais

- [ ] Login;
- [ ] Dashboard;
- [ ] Contatos;
- [ ] Importação de contatos;
- [ ] Campanhas;
- [ ] Modelos de mensagens;
- [ ] Configurações.

### Fase 3 — Mensageria

- [ ] Integração com WhatsApp;
- [ ] integração com Messenger;
- [ ] caixa de entrada;
- [ ] status em tempo real;
- [ ] histórico de conversas;
- [ ] respostas rápidas.

### Fase 4 — Gestão e relatórios

- [ ] usuários e permissões;
- [ ] relatórios;
- [ ] auditoria;
- [ ] exportação;
- [ ] indicadores;
- [ ] painel administrativo.

### Fase 5 — Evolução SaaS

- [ ] múltiplas empresas;
- [ ] múltiplos números;
- [ ] múltiplas páginas;
- [ ] planos e assinaturas;
- [ ] cobrança recorrente;
- [ ] personalização por cliente.

---

## Padrão de commits

```text
feat: adiciona cadastro de contatos
fix: corrige validação de telefone
docs: atualiza documentação
style: ajusta layout do dashboard
refactor: reorganiza serviço de autenticação
test: adiciona testes do formulário
chore: atualiza dependências
```

---

## Branches

```text
main
develop
feature/nome-da-funcionalidade
fix/nome-da-correcao
release/versao
```

Exemplo:

```bash
git checkout -b feature/dashboard
git add .
git commit -m "feat: cria estrutura inicial do dashboard"
git push origin feature/dashboard
```

---

## Testes

O projeto deverá incluir testes para:

- componentes;
- serviços;
- guards;
- interceptadores;
- formulários;
- validações;
- fluxos de autenticação;
- permissões;
- campanhas;
- tratamento de erros.

```bash
ng test
```

---

## Qualidade de código

- Clean Code;
- SOLID;
- componentes reutilizáveis;
- responsabilidade única;
- tipagem estrita;
- organização por funcionalidade;
- tratamento centralizado de erros;
- validações reutilizáveis;
- documentação clara;
- revisão de código;
- acessibilidade;
- performance.

---

## Contribuição

Contribuições são bem-vindas.

1. Faça um fork;
2. crie uma branch;
3. implemente a melhoria;
4. execute os testes;
5. crie um commit;
6. envie a branch;
7. abra um Pull Request.

```bash
git checkout -b feature/minha-melhoria
git commit -m "feat: adiciona nova funcionalidade"
git push origin feature/minha-melhoria
```

---

## Licença

Este projeto poderá ser distribuído sob a licença MIT. Consulte o arquivo `LICENSE` para mais informações.

---

## Autor

<div align="center">

### César Augusto Pacheco Ferreira

Engenheiro de Software e Desenvolvedor Full Stack

[![GitHub](https://img.shields.io/badge/GitHub-capf01-181717?style=for-the-badge&logo=github)](https://github.com/capf01)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-capf01-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/capf01/)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Contato-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/5592995054721)

</div>

---

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00C2A3,100:0A1F44&height=130&section=footer"/>

**Omini CRM — relacionamento inteligente, comunicação integrada e gestão com segurança.**

</div>
# Omini-CRM
