> Cadastro 1.5.0: aplicar V1–V7 e configurar chaves de dados no backend antes de iniciar. Não gerar chaves novas sobre banco existente sem rotação; [instruções de geração, backup e recuperação](../api/DADOS-PESSOAIS.md). Backups do banco e chaves correspondentes devem ser preservados separadamente.

> Atualização 22/11/2026: contrato atual 1.4.0, perfis ADMIN/MEDICO/PACIENTE e migrações V1–V6. V6 renomeia ADMINISTRADOR para ADMIN sem excluir registros. Menções à V5 e a perfis anteriores abaixo preservam o histórico. Execução e validação: [guia OAuth](../api/INTEGRACAO-OAUTH.md).

# Ambientes do banco — Agendamentos SA

| Ambiente | Onde roda | Quem usa | Dados |
|---|---|---|---|
| Desenvolvimento | PostgreSQL 16+ na máquina de cada integrante | Cada integrante, para programar e testar | Dados de demonstração (perfil `dev`) ou criados no teste |
| Produção | Neon (PostgreSQL gerenciado, plano gratuito) | Backend publicado e apresentação da SA | Só o que for cadastrado pelo sistema; nunca dados de demonstração automáticos |

Nos dois ambientes a estrutura vem das mesmas migrações Flyway do backend. Ninguém cria ou altera tabela à mão.

## Desenvolvimento local

1. Suba um PostgreSQL 16 ou superior. Com Docker:

   ```bash
   docker run --name agenda-sa-db -e POSTGRES_DB=agenda_sa -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres:17
   ```

2. Crie o arquivo `.env` na raiz do backend (o `.gitignore` já o ignora):

   ```properties
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=agenda_sa
   DB_USERNAME=postgres
   DB_PASSWORD=postgres
   GOOGLE_CLIENT_ID=<cliente-web-do-backend>
   GOOGLE_CLIENT_SECRET=<segredo-do-cliente-web>
   MASTER_EMAIL=<conta-google-verificada-do-administrador>
   GOOGLE_REDIRECT_URI=http://localhost:8080/login/oauth2/code/google
   FRONTEND_URL=http://localhost:5173
   BACKEND_URL=http://localhost:8080
   SESSION_COOKIE_SECURE=false
   ```

3. Rode o backend. Na primeira subida de um banco novo o Flyway aplica V1 a V12; em banco existente, aplica somente as migrações pendentes, preservando os dados.
4. Para demonstração, configure primeiro as variáveis Google e MASTER_EMAIL. O script `scripts/demo-local.ps1` usa PostgreSQL na porta 5433 e banco `agenda_sa_demo`; o perfil dev carrega dados fictícios, sem senhas e sem acesso automático. Entre com a conta Google Master real e emita convites para contas reais. Não existem credenciais Demo@1234 ou login dev por senha. Não apague banco com dados para renovar datas; use apenas ambiente descartável quando precisar recriar a demonstração.
5. Para conferir as restrições do banco, rode [validacao_restricoes.sql](validacao_restricoes.sql) no DBeaver, pgAdmin ou psql. Ele desfaz tudo no fim.

Recriação de banco é somente para ambientes descartáveis e após conferir o destino. Bancos com dados devem receber migrações versionadas e backup.

## Produção (Neon)

O roteiro integrado de publicação está na seção [Render, Vercel e Neon](#publicação-render-vercel-e-neon). A configuração do projeto separa a origem interna da API no Render do endereço público usado pelo navegador, convites e callbacks Google.

### Por que o Neon

- PostgreSQL gerenciado com conexão JDBC/SSL, sem instalar o banco no serviço da API.
- Capacidade, suspensão por inatividade e retenção de backups dependem do plano e da configuração atual do projeto; confira esses limites no console antes do aceite operacional.
- PostgreSQL 17 com a extensão `btree_gist`, que a V1 usa para barrar horários sobrepostos.

### Como criar

1. Conta em [neon.com](https://neon.com), entrando com o GitHub.
2. Projeto `agendamentos-sa`, PostgreSQL 17, região AWS São Paulo (`sa-east-1`) se ela aparecer na lista. Se não aparecer, use a mesma região onde o backend for publicado.
3. Banco `agenda_sa` (o Neon cria um `neondb` padrão; crie o `agenda_sa` em Databases ou use `DB_NAME=neondb`).
4. Em **Connect**, copie host, usuário e senha da conexão direta (o host sem `-pooler`).
5. Primeira subida: configure as variáveis privadas do ambiente de produção e rode o backend **sem** o perfil `dev`. O Flyway cria a `flyway_schema_history` em banco novo e aplica V1 a V12; em banco existente, aplique as migrações pendentes após backup, sem recriar dados.

   ```properties
   SPRING_DATASOURCE_URL=jdbc:postgresql://<host-do-neon>/agenda_sa?sslmode=require
   DB_USERNAME=<usuario>
   DB_PASSWORD=<senha>
   ```

   A variável `SPRING_DATASOURCE_URL` substitui a URL montada pelo `application.yaml` e exige conexão criptografada com o banco.

6. Conferência no SQL Editor do Neon:

   ```sql
   SELECT version, description, success FROM flyway_schema_history ORDER BY installed_rank;
   ```

   Devem aparecer V1 a V12 com `success = true`. A V12 registra novas revogações com autor/data; ausência de autoria antiga não deve ser preenchida artificialmente.

7. Primeiro administrador: configure MASTER_EMAIL, GOOGLE_CLIENT_ID e GOOGLE_CLIENT_SECRET no serviço. Após Flyway V5, o ApplicationRunner cria o Master automaticamente e sem senha. Não execute o antigo criar-admin.sql. Cadastros comuns precisam de convite; o Master vincula seu primeiro sub ao e-mail Google verificado configurado.

### Configuração de autenticação publicada

- `GOOGLE_REDIRECT_URI` deve coincidir exatamente com o cliente OAuth Web do Google Cloud. Na topologia Vercel/Render com proxy, use `https://SEU-PROJETO.vercel.app/login/oauth2/code/google`, conforme o roteiro abaixo.
- Na topologia preparada, configure `FRONTEND_URL`, `BACKEND_URL` e `CORS_ALLOWED_ORIGINS` com a mesma origem pública da Vercel. Use `SESSION_COOKIE_SECURE=true` e `SESSION_COOKIE_SAME_SITE=lax`; o navegador acessa login e API pela mesma origem.
- `SESSION_TIMEOUT=30m` e `INVITE_TTL=PT24H` são os padrões. Não configure JWT_SECRET; não há JWT próprio.
- OIDC solicita apenas openid/email/profile. Esses escopos básicos têm exceção à lista de usuários de teste do Google; o consentimento adicional Calendar deve seguir suas regras próprias. Entrar no Google não dispensa cadastro/convite no Agenda SA. [Público e exceções OAuth](https://support.google.com/cloud/answer/15549945).
- Guarde o client secret somente no backend. Desde a decisão de 28/11, valide sessão/cookies e retorno OAuth no PWA instalado e no painel publicado em HTTPS. O PWA substitui Capacitor/APK; não há cliente Android ou fallback por token. A validação do aplicativo instalado está pendente.
- Sessões são locais à instância: múltiplas instâncias exigem afinidade ou armazenamento compartilhado.

## Publicação Render, Vercel e Neon

Estado: arquivos de deploy preparados e verificações locais executadas. Nenhum serviço Render, projeto Vercel ou banco Neon foi criado por esta implementação. A URL real da API ainda deve ser preenchida após criar o serviço. Os exemplos abaixo usam nomes fictícios; substitua-os pelos endereços definitivos, sem barra no fim da origem.

### Arquivos e responsabilidades

| Repositório | Arquivos | Função |
|---|---|---|
| Backend, branch `master` | `Dockerfile`, `.dockerignore`, `docker/start.sh` | Build Maven/Java 21 e execução não privilegiada do JAR. A porta usa `PORT` do Render, depois `SERVER_PORT`, depois 8080. |
| Backend | `render.yaml`, `deployment.env.example` | Blueprint da API, health check existente e nomes das variáveis. Segredos são preenchidos no Render; o exemplo não é um arquivo de credenciais. |
| Frontend, branch `main` | `vercel.json`, `scripts/build-vercel.mjs`, `scripts/vercel-config.mjs` | Geração da saída Vercel v3 com proxy configurado por `BACKEND_ORIGIN`, arquivos estáticos e regras de cache do PWA. |

O Dockerfile copia somente `pom.xml`, fontes de produção e o script de inicialização. `.env`, caches, banco local, testes e arquivos Git não entram no contexto. O build da imagem não executa testes; as verificações devem ocorrer antes da publicação. Atributos Git mantêm o script POSIX com LF, inclusive em checkout Windows.

### 1. Preparar o banco Neon

Crie um banco de produção dedicado ou selecione uma base existente que será preservada. Obtenha a conexão JDBC e mantenha usuário/senha em variáveis separadas no Render:

```dotenv
SPRING_DATASOURCE_URL=jdbc:postgresql://SEU-HOST-NEON/agenda_sa?sslmode=require
DB_USERNAME=USUARIO_DO_BANCO
DB_PASSWORD=SENHA_DO_BANCO
```

Use a mesma região do serviço quando disponível. O usuário do banco precisa conseguir executar as migrações, incluindo a extensão `btree_gist` usada pelo contrato. Flyway aplica V1–V12 em uma base nova; em base existente aplica apenas o que falta. Não recrie uma base com dados. Preserve o backup e as chaves/versões AES/HMAC correspondentes antes de atualizar uma base existente.

### 2. Criar os projetos e obter os endereços

No Render, conecte `agendamentos-sa-backend`, branch `master`, por **New > Blueprint**, selecionando `render.yaml`, ou crie um **Web Service** com runtime **Docker**, contexto `.` e arquivo `./Dockerfile`. Não use Static Site para a API. Preencha os campos `sync: false` no painel; a autenticação exige um cliente OAuth Web e Master válido já no início.

Na Vercel, importe `agendamentos-sa-frontend`, branch `main`, e reserve o domínio estável de produção do projeto. Use as configurações de `vercel.json`: preset **Other** (`framework: null`), instalação `npm ci`, build `npm run build:vercel`, sem override manual do diretório de saída. O projeto continua React/Vite; o preset permite utilizar a saída de publicação gerada. Use Node compatível com Vite 7, como 22.x atualizado ou 24.x.

Antes de publicar, confirme que `package.json`, `vercel.json` e `scripts/build-vercel.mjs` foram commitados e enviados à branch `main`. O erro `Missing script: "build:vercel"` indica que o pacote clonado não contém esse comando; confira o commit no início do log. Crie um deployment da versão mais recente de `main`, pois repetir o deployment antigo reutiliza o commit antigo. Avisos de instalação anteriores a esse erro não são sua causa.

Os endereços podem ser obtidos nas configurações dos projetos antes de concluir o aceite. Se uma primeira tentativa ocorrer com variáveis ausentes, complete-as e repita o deploy. Não substitua os endereços finais por localhost ou por um domínio provisório no cliente Google. O build da Vercel falha com mensagem explícita enquanto `BACKEND_ORIGIN` não estiver configurada.

O Blueprint inicia com plano `free`, uma instância por padrão, deploy automático desativado e Calendar desabilitado. É uma configuração inicial para validação/apresentação. O plano gratuito pode suspender o processo por inatividade; lembretes e workers só executam enquanto ele está ativo. Para operação contínua, selecione um plano adequado no Render antes do aceite operacional. Não aumente o número de instâncias sem resolver o armazenamento/afinidade de sessões. [Render: Docker](https://render.com/docs/docker), [Blueprint](https://render.com/docs/blueprint-spec) e [limites do plano gratuito](https://render.com/docs/free).

### 3. Configurar a Vercel

Defina estas variáveis no ambiente **Production** e faça novo deploy depois de alterá-las:

| Variável | Valor |
|---|---|
| `BACKEND_ORIGIN` | Origem HTTPS real da API no Render, por exemplo `https://SUA-API.onrender.com`, sem `/api/v1`, credenciais, query ou fragmento |
| `VITE_API_BASE_URL` | Vazia; as chamadas usam a origem do frontend |
| `VITE_USE_MOCK` | `false` |

Não configure segredos Google, senha do banco, chaves ou tokens na Vercel. `BACKEND_ORIGIN` não é segredo e não tem prefixo VITE: ela configura o roteamento gerado, sem substituir o cliente HTTP do navegador. O script também recusa ativação explícita de mocks, base de API externa ou origem que aponte para o próprio frontend.

O build emite `.vercel/output/config.json` e `.vercel/output/static/` segundo a [Build Output API](https://vercel.com/docs/build-output-api). Não publique apenas `dist/` nesse fluxo, pois isso descartaria as regras do proxy. A pasta `.vercel/` fica ignorada no Git, preservando o vínculo local do projeto.

São encaminhados todos os métodos de `/api`, `/oauth2`, `/login/oauth2` e `/convite` ao Render. Respostas dessas rotas não podem receber cache de navegador/CDN. Query strings, corpo JSON, cookies e CSRF devem chegar ao backend; redirecionamentos e `Set-Cookie` devem voltar intactos. Erros da API, inclusive 401/403/503, não são convertidos em HTML do frontend. Não existe proxy genérico para URLs fornecidas pelo cliente.

O painel `/` serve seu próprio HTML; `/app/` serve o HTML do PWA e o manifesto tem escopo `/app/`. HTML, manifesto e `/app/sw.js` exigem revalidação. Assets versionados recebem cache imutável; arquivos inexistentes retornam 404. O service worker continua restrito ao PWA e nunca armazena a API. [Configuração e rotas Vercel](https://vercel.com/docs/build-output-api/configuration).

### 4. Configurar o backend e o Google

Considere `https://SEU-PROJETO.vercel.app` o endereço público estável. Mesmo que a API execute no Render, use esse endereço público nas variáveis abaixo, pois essas rotas são encaminhadas ao backend pelo proxy:

```dotenv
FRONTEND_URL=https://SEU-PROJETO.vercel.app
BACKEND_URL=https://SEU-PROJETO.vercel.app
CORS_ALLOWED_ORIGINS=https://SEU-PROJETO.vercel.app
GOOGLE_REDIRECT_URI=https://SEU-PROJETO.vercel.app/login/oauth2/code/google
SERVER_FORWARD_HEADERS_STRATEGY=framework
SESSION_COOKIE_SECURE=true
SESSION_COOKIE_SAME_SITE=lax
```

`BACKEND_URL` é a base dos links públicos de convite e do início OAuth após abrir um convite, não o destino interno do proxy. Esse redirecionamento usa URL absoluta configurada para manter o navegador na origem pública mesmo quando o proxy informa o host Render. `FRONTEND_URL` continua na raiz, preservando o retorno atual e o encaminhamento ao PWA por marcador temporário. O login deve começar pela aplicação pública na Vercel; não misture login direto no Render com callback na Vercel, pois os cookies pertencem ao host visto pelo navegador. Não configure um domínio de cookie compartilhado.

No Render, preencha também `MASTER_EMAIL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `DATA_ENCRYPTION_KEY_BASE64`, `DATA_ENCRYPTION_KEY_VERSION` e `CPF_HMAC_KEY_BASE64`, além dos dados do banco. As três chaves de dados/CPF/Calendar são independentes, com 32 bytes aleatórios em base64, e permanecem estáveis entre deploys. Para uma base existente, preserve versões, chaves e mapas anteriores; não gere substitutos a cada inicialização. Consulte [proteção de dados](../api/DADOS-PESSOAIS.md).

No mesmo cliente OAuth Web do Google Cloud, registre exatamente o callback OIDC público e, quando habilitar Calendar, seu callback separado:

```text
https://SEU-PROJETO.vercel.app/login/oauth2/code/google
https://SEU-PROJETO.vercel.app/api/v1/integracoes/google-agenda/callback
```

Para habilitar Calendar no Render, configure `GOOGLE_AGENDA_ENABLED=true`, `GOOGLE_AGENDA_REDIRECT_URI` com o segundo endereço, `GOOGLE_AGENDA_RETURN_URI` com a raiz pública e a chave/versão `GOOGLE_AGENDA_ENCRYPTION_KEY_BASE64`/`GOOGLE_AGENDA_KEY_VERSION`. Reutilize o cliente do login e mantenha os mapas de versões anteriores quando houver dados. Configure consentimento, usuários de teste e escopo conforme [GOOGLE-AGENDA.md](../api/GOOGLE-AGENDA.md). Nenhum callback do frontend recebe ou armazena tokens Google.

Use o domínio Production fixo no primeiro aceite. URLs de Preview não estão liberadas automaticamente em CORS/OAuth e exigem configuração isolada; não use curingas para contornar isso.

### 5. Validar antes de disponibilizar aos usuários

No Render, mantenha o health check `GET /api/v1/auth/status`, público e sem cache. A mesma rota pela Vercel deve retornar JSON, sem redirecionamento para HTML. Valide entrada pelo Google, convite com a conta correspondente, sessão recuperada ao atualizar a página, CSRF em uma escrita e logout seguido de `GET /api/v1/auth/me` com 401.

Depois, valide consultas, permissões dos três perfis, notificações e consentimento Calendar separado. Instale `/app/` em aparelho real, confira o retorno OAuth ao contexto correto e teste abertura/recarregamento offline após um primeiro acesso online. ADMIN/MEDICO devem receber a orientação de usar o painel. Confirme cache sem dados pessoais, atualização por ação do usuário e ausência de reenvio automático de escritas.

As verificações locais incluem build do JAR, sintaxe e precedência de portas do entrypoint, validação do Blueprint no schema oficial Render, conferência das opções usadas no schema oficial Vercel, 7 testes das regras geradas com tráfego HTTP fictício e 18 testes unitários do frontend, além de lint/typecheck. Os testes de proxy usam emulação local do roteamento, não a infraestrutura Vercel. Docker não está instalado no ambiente de implementação, portanto a construção/execução da imagem ainda deve ser validada no Render ou em máquina com Docker. Nenhum resultado local comprova provisionamento, DNS, TLS, login Google real ou banco de produção.

Para conferir o pacote Vercel localmente depois de obter a URL real:

```powershell
cd agendamentos-sa-frontend
$env:BACKEND_ORIGIN='https://SUA-API.onrender.com'
npm run build:vercel
```

O teste `npm run test:deploy` usa endereço fictício e grava o pacote apenas em `test-results/deployment-build/`, evitando sobrescrever uma saída real em `.vercel/output/`. Não publique os artefatos de teste.

### Regras

- A senha do banco de produção fica só com quem administra o banco (Luís) e com quem publica o backend. Nunca em repositório, Trello, print ou documento compartilhado. Se vazar, troque em **Roles → Reset password** no Neon e atualize o backend publicado.
- Ninguém aponta o backend local para produção. Teste é no banco local.
- Nunca rode o backend com o perfil `dev` ligado ao banco de produção: ele grava os dados de demonstração.
- A primeira requisição depois de um tempo parado demora um pouco mais, porque o Neon religa o processamento. Antes da apresentação, abra o sistema alguns minutos antes.
- O plano gratuito guarda pouco histórico para restauração. Antes da apresentação, faça uma cópia com `pg_dump`.
