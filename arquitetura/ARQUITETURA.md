# Decisão vigente — PWA substitui Capacitor/APK (28/11/2026)

O aplicativo do paciente será entregue como PWA do mesmo projeto React + Vite utilizado pelo painel. A entrada do PWA será exclusiva de PACIENTE, com o perfil obtido da sessão existente. ADMIN e MEDICO continuam no painel web; o acesso web atual do paciente permanece disponível. A entrega não inclui Capacitor, projeto Android, geração/assinatura de APK ou plugin nativo de login Google.

Implementação local: entrada `/app/` com o mesmo `src/main.jsx`; manifesto, endereço inicial e escopo `/app/`; ícones gerados a partir do símbolo existente; service worker produzido pelo build Vite em `/app/sw.js`, registrado somente em produção. O painel raiz continua sem manifesto e fora do controle do worker. A entrada obtém o perfil por `GET /api/v1/auth/me` e monta as telas existentes apenas para PACIENTE. A detecção de modo instalado adapta a interface e não é um limite de autorização. Os endpoints continuam protegidos pelo backend.

O backend mantém o retorno OAuth fixo ao painel. Antes de navegar ao login ou consentimento Calendar a partir do aplicativo, um marcador de retorno guarda somente um timestamp em sessionStorage, válido por 15 minutos. Na mesma aba, o bootstrap da raiz consome o marcador e encaminha para `/app/`, preservando apenas os parâmetros `auth_error`/`google_agenda`. Não há destino arbitrário, identidade ou token persistido. O botão de abrir o painel limpa o marcador. Sem acesso ao armazenamento ou com retorno em outro contexto, o fluxo original permanece no painel; o paciente pode abrir `/app/` novamente. Continuidade de cookies/retorno entre contextos reais continua sujeita ao aceite por dispositivo.

O service worker não deve interceptar ou armazenar respostas autenticadas, API, convites, login ou callbacks OAuth. Não haverá armazenamento offline de dados pessoais nem fila/repetição automática de escritas. Mudanças de versão deverão preservar formulários em andamento e solicitar a atualização ao usuário. A matriz de compatibilidade será documentada com os resultados efetivos de validação.

Estado: implementação local e testes automatizados concluídos; publicação HTTPS e aceite com Google/dispositivos reais pendentes. O bloqueio offline verifica a sessão antes de liberar o PWA na reconexão. A disponibilidade é atualizada sem reenviar escritas; páginas com formulário modal aberto adiam sua atualização até o fechamento para preservar o preenchimento. As árvores de pastas Capacitor abaixo descrevem a proposta anterior, substituída por esta decisão. Detalhes de publicação e matriz de validação estão no README do frontend. [Requisitos](../requisitos/REQUISITOS.md), [FE-01M](../organizacao/BACKLOG.md#fe-01m) e [autenticação vigente](../api/INTEGRACAO-OAUTH.md).

# Decisões vigentes — REST 1.6.0

Esta atualização prevalece sobre decisões históricas incompatíveis abaixo. O backend implementa médicos, agendas, bloqueios, disponibilidade, agendamentos e notificações com as sessões OIDC/CSRF/CORS existentes. Controller valida contrato; Service aplica regras/transação; repositórios JPA cuidam das entidades; JDBC parametrizado atende projeções, filas e locks PostgreSQL.

Todas as alterações de agenda/bloqueio/consulta usam o mesmo lock do médico. Agendamentos possuem também versão/lock próprio e constraints GiST de sobreposição por médico e paciente. Estado de consulta e Outbox são atômicos. HTTP Google não participa da transação principal nem mantém transação SQL aberta. Consistência externa eventual, com deduplicação e reconciliação do estado atual.

Notificações somente internas nesta entrega; email/Brevo/.ics ficam fora. Google Agenda é opcional do PACIENTE, com mesmo cliente OAuth do SSO, state/nonce/PKCE, refresh token AES-GCM e mesma identidade sub do SSO. O login não solicita Calendar. PostgreSQL permanece a fonte oficial; nenhum compromisso pessoal é importado. [Arquitetura Outbox](OUTBOX.md), [consentimento/configuração](../api/GOOGLE-AGENDA.md).

---

> Atualização 1.5.0: dados pessoais dos três perfis permanecem em Usuario, protegidos por serviço central AES-256-GCM e índice HMAC do CPF. DTOs gerais não expõem os campos; consultas específicas exigem ADMIN ou proprietário. OAuth/sessões/CSRF permanecem. [Contrato](../api/DADOS-PESSOAIS.md).

> Atualização 22/11/2026: contrato atual 1.4.0, perfis ADMIN/MEDICO/PACIENTE e migrações V1–V6. V6 renomeia ADMINISTRADOR para ADMIN sem excluir registros. Menções à V5 e a perfis anteriores abaixo preservam o histórico. Execução e validação: [guia OAuth](../api/INTEGRACAO-OAUTH.md).

# Arquitetura — Agendamentos SA

## Visão geral

```mermaid
flowchart LR
    web["Painel web<br>React + Vite<br>(ADMIN e MEDICO; acesso web do PACIENTE preservado)"] -->|HTTPS + JSON| api
    app["PWA /app/<br>Mesmo projeto React + Vite<br>(PACIENTE)"] -->|HTTPS + JSON| api
    web & app -. "Entrar com Google" .-> google["Google<br>(login)"]
    api -. "Authorization Code + OIDC<br>callback e sessão segura" .-> google
    api["API REST<br>Spring Boot 4 / Java 21"] -->|JDBC + Flyway| db[("PostgreSQL<br>produção: Neon")]
    envio["Envio de notificações<br>processo agendado"] -->|lê PENDENTE,<br>marca ENVIADA ou FALHA| db
    envio -->|API HTTP| brevo["Brevo<br>(e-mail com convite .ics)"]
    api -. grava notificação<br>na mesma transação .-> db
```

Decisões de 17/11/2026 (DEC-02): o login é só pela conta Google; a atualização solicitada em 21/11 substitui o JWT próprio por sessão OIDC, CSRF e cadastro por convite; o e-mail sai pela API HTTP da Brevo, porque o plano gratuito do Render bloqueia SMTP; o e-mail leva um convite de agenda (`.ics`), e o sistema não grava nada na agenda Google de ninguém. A tela do médico (painel ou app) está em decisão (DEC-04).

| Parte | Tecnologia | Repositório | Situação em 15/11/2026 |
|---|---|---|---|
| API | Spring Boot 4.1, Java 21, Spring Data JPA, Flyway, Spring Security | `faculdade-ads-senai/agendamentos-sa-backend` | CRUD de usuários pronto; agenda, bloqueios e horários disponíveis no PR #2 |
| Painel web | React 19, Vite, Tailwind CSS (JavaScript) | `VictorKLing/frontend-agendamento` | Login e usuários integrados |
| App do paciente (revisão de 28/11) | PWA React + Vite, substitui o Capacitor da proposta de 15/11 | Mesmo projeto do frontend | Implementado localmente; aceite externo pendente |
| Banco | PostgreSQL 16+ | migrações no backend (`src/main/resources/db/migration`) | V1, V2 e V3 prontas; produção no Neon (ver [ambientes](../banco-de-dados/AMBIENTES.md)) |
| Documentação | Markdown e OpenAPI | `agendamentos-sa-docs` (este) | Versão 1.1 |

Princípios:

- Os dois clientes falam só com a API; nenhum acessa o banco direto.
- O banco é definido pelas migrações Flyway. O Hibernate só confere se as entidades batem com ele (`ddl-auto=validate`).
- Conflito de horário é barrado no próprio banco (restrição de exclusão), não só na aplicação. Assim dois pedidos simultâneos não reservam o mesmo horário.
- As notificações são gravadas junto com o agendamento e enviadas depois por um processo separado (caixa de saída transacional). É o conceito de sistemas distribuídos da SA; detalhes em [Notificações assíncronas](../banco-de-dados/MODELO_DADOS.md#notificações-assíncronas-conceito-de-sistemas-distribuídos).
- O contrato da API está em [api/openapi.yaml](../api/openapi.yaml).

As estruturas de pastas abaixo foram definidas pelo grupo e migradas dos arquivos de texto do Google Drive (pasta "Desenvolvimento Web - SA"). O código nos repositórios é a referência quando houver diferença.

## Implementação local conferida em 21/11/2026

O checkout do backend contém os módulos `com.agendaSa.auth`, `usuarios` e `convites`, além de Flyway V1–V5. As árvores abaixo são planejamento e histórico, não inventário de classes existentes. As tabelas de agendas e consultas existem, mas os respectivos controllers/services não estão neste checkout; referências a PRs e branches antigas não significam merge confirmado.

- Login: navegador → `/oauth2/authorization/google` → Google → `/login/oauth2/code/google` → sessão local e destino fixo `FRONTEND_URL`.
- Identidade: `google_id` armazena o `sub` validado. E-mail verificado é usado no vínculo por convite ou primeiro acesso Master; acessos posteriores usam sub.
- Autorização: perfil do banco, relido por requisição; ADMIN, MEDICO e PACIENTE. Cadastro público e login dev por senha foram removidos.
- Convites: `/convite/{token}`, hash no banco, contexto associado ao state OAuth, ativação e consumo na mesma transação com bloqueio de linha.
- Master: ApplicationRunner transacional e idempotente por `MASTER_EMAIL`, sem senha ou convite.
- Clientes web: cookies com `credentials: include`, CSRF nas escritas e POST de logout. Nenhum token de acesso em sessionStorage/localStorage.
- Mobile (critério revisado em 28/11): validar o PWA instalado, retorno OAuth, continuidade da sessão/cookies e SameSite/CORS no domínio HTTPS e nos navegadores/dispositivos da matriz de aceite. Não há APK ou fluxo nativo de envio de idToken; a integração no PWA instalado ainda não foi comprovada.
- Sessões ficam na instância. Publicação com múltiplas instâncias exige afinidade ou armazenamento compartilhado; não adicionar JWT como alternativa.
## Estruturas planejadas

### Backend (versão 2, atual)

Arquivo de origem: `Arquitetura-BackEnd_v2.txt`.

```
src/
└── main/
    ├── java/
    │   └── com/
    │       └── agendasa/
    │           ├── agendamentos/
    │           │   ├── controller/
    │           │   ├── dto/
    │           │   ├── entity/
    │           │   ├── mapper/
    │           │   ├── repository/
    │           │   └── service/
    │           ├── agendas/
    │           │   ├── controller/
    │           │   ├── dto/
    │           │   ├── entity/
    │           │   ├── mapper/
    │           │   ├── repository/
    │           │   └── service/
    │           ├── autenticacao/
    │           │   ├── controller/
    │           │   ├── dto/
    │           │   ├── entity/
    │           │   ├── mapper/
    │           │   ├── repository/
    │           │   └── service/
    │           ├── config/
    │           │   └── security/
    │           ├── medicos/
    │           │   ├── controller/
    │           │   ├── dto/
    │           │   ├── entity/
    │           │   ├── mapper/
    │           │   ├── repository/
    │           │   └── service/
    │           ├── notificacoes/
    │           │   ├── controller/
    │           │   ├── dto/
    │           │   ├── entity/
    │           │   ├── mapper/
    │           │   ├── repository/
    │           │   └── service/
    │           ├── shared/
    │           │   ├── dto/
    │           │   ├── enums/
    │           │   ├── exception/
    │           │   └── util/
    │           └── usuarios/
    │               ├── config/
    │               ├── controller/
    │               │   └── v1/
    │               ├── dto/
    │               ├── exception/
    │               ├── mapper/
    │               ├── model/
    │               ├── repository/
    │               ├── service/
    │               └── validation/
    └── resources/
        └── db/
            └── migration/
```

### Histórico substituído: aplicativo Capacitor em JavaScript

Esta árvore representa a proposta anterior. A entrega vigente é PWA no frontend existente, conforme a decisão de 28/11 no início deste documento.

Arquivo de origem: `Arquitetura-frontend.txt`.

```
agenda-sa-mobile/
│
├── android/
│
├── public/
│   ├── favicon.ico
│   └── images/
│
├── src/
│   │
│   ├── assets/
│   │   ├── images/
│   │   └── icons/
│   │
│   ├── components/
│   │   ├── ui/
│   │   │   ├── Button.jsx
│   │   │   ├── Input.jsx
│   │   │   ├── Modal.jsx
│   │   │   ├── Loading.jsx
│   │   │   └── EmptyState.jsx
│   │   │
│   │   ├── layout/
│   │   │   ├── AppLayout.jsx
│   │   │   ├── Header.jsx
│   │   │   ├── BottomNavigation.jsx
│   │   │   └── Sidebar.jsx
│   │   │
│   │   ├── auth/
│   │   │   ├── LoginForm.jsx
│   │   │   └── CadastroForm.jsx
│   │   │
│   │   ├── medicos/
│   │   │   ├── MedicoCard.jsx
│   │   │   └── MedicoList.jsx
│   │   │
│   │   ├── horarios/
│   │   │   ├── Calendario.jsx
│   │   │   └── HorarioCard.jsx
│   │   │
│   │   └── consultas/
│   │       ├── ConsultaCard.jsx
│   │       └── ConsultaStatus.jsx
│   │
│   ├── pages/
│   │   ├── Login.jsx
│   │   ├── Cadastro.jsx
│   │   ├── Home.jsx
│   │   ├── Medicos.jsx
│   │   ├── Horarios.jsx
│   │   ├── AgendarConsulta.jsx
│   │   ├── MinhasConsultas.jsx
│   │   ├── Historico.jsx
│   │   └── Perfil.jsx
│   │
│   ├── services/
│   │   ├── api.js
│   │   ├── authService.js
│   │   ├── medicoService.js
│   │   ├── horarioService.js
│   │   ├── agendamentoService.js
│   │   └── usuarioService.js
│   │
│   ├── contexts/
│   │   ├── AuthContext.jsx
│   │   └── AppContext.jsx
│   │
│   ├── hooks/
│   │   ├── useAuth.js
│   │   ├── useMedicos.js
│   │   ├── useHorarios.js
│   │   └── useConsultas.js
│   │
│   ├── routes/
│   │   ├── AppRoutes.jsx
│   │   ├── PrivateRoute.jsx
│   │   └── PublicRoute.jsx
│   │
│   ├── utils/
│   │   ├── formatDate.js
│   │   ├── formatPhone.js
│   │   └── validators.js
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── capacitor.config.js
├── index.html
├── package.json
├── vite.config.js
└── .gitignore
```

### Histórico substituído: aplicativo Capacitor em TypeScript

Esta árvore também foi substituída pela entrega PWA em React/JSX no frontend existente.

Arquivo de origem: `Arquitetura-FrontEnd-Mobile.txt`.

```
agenda-sa-mobile/
├── android/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── layout/
│   │   └── ui/
│   │
│   ├── pages/
│   │   ├── Login.tsx
│   │   ├── Cadastro.tsx
│   │   ├── Home.tsx
│   │   ├── Medicos.tsx
│   │   ├── Horarios.tsx
│   │   ├── AgendarConsulta.tsx
│   │   ├── MinhasConsultas.tsx
│   │   ├── Historico.tsx
│   │   └── Perfil.tsx
│   │
│   ├── services/
│   │   ├── api.ts
│   │   ├── authService.ts
│   │   └── agendamentoService.ts
│   │
│   ├── contexts/
│   │   └── AuthContext.tsx
│   ├── hooks/
│   ├── routes/
│   ├── types/
│   ├── App.tsx
│   └── main.tsx
│
├── capacitor.config.ts
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

### Backend (versão 1, substituída pela versão 2)

Arquivo de origem: `Arquitetura-BackEnd_v1.txt`.

```
agenda-sa-backend/
├── pom.xml
├── Dockerfile
├── .env.example
├── src/
│   ├── main/
│   │   ├── java/com/agendasa/
│   │   │   ├── AgendaSaApplication.java
│   │   │   │
│   │   │   ├── config/
│   │   │   │   ├── SecurityConfig.java
│   │   │   │   └── CorsConfig.java
│   │   │   │
│   │   │   ├── autenticacao/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   └── dto/
│   │   │   │
│   │   │   ├── usuarios/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── model/
│   │   │   │   └── dto/
│   │   │   │
│   │   │   ├── medicos/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── model/
│   │   │   │   └── dto/
│   │   │   │
│   │   │   ├── agendas/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── model/
│   │   │   │   └── dto/
│   │   │   │
│   │   │   ├── agendamentos/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── model/
│   │   │   │   └── dto/
│   │   │   │
│   │   │   ├── notificacoes/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   └── model/
│   │   │   │
│   │   │   └── shared/
│   │   │       └── exception/
│   │   │
│   │   └── resources/
│   │       ├── application.yml
│   │       └── db/migration/
│   │           └── V1__initial_schema.sql
│   │
│   └── test/
│       └── java/com/agendasa/
└── README.md
```
