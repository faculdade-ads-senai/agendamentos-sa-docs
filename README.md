> Contrato vigente: [OpenAPI 1.6.1](api/openapi.yaml), migrações V1–V12, painel integrado e PWA do paciente em `/app/`. Histórico administrativo de consultas/convites inclui responsável e data; ausência de autoria em registros antigos não é preenchida artificialmente. [Cadastro e proteção de dados pessoais](api/DADOS-PESSOAIS.md).

> Histórico de 22/11/2026: contrato 1.4.0 e migrações V1–V6. V6 renomeou ADMINISTRADOR para ADMIN sem excluir registros. Menções a versões anteriores abaixo preservam o histórico. Execução e configuração atuais: [guia OAuth](api/INTEGRACAO-OAUTH.md).

# Agendamentos SA — Documentação

> Decisão de produto de 28/11/2026: o PWA do paciente substitui integralmente a entrega React + Capacitor/APK. ADMIN e MEDICO continuam no painel web; o paciente mantém também o acesso web existente. A implementação local está disponível em `/app/`, com instalação, cache estático e bloqueio offline testados; publicação HTTPS e aceite Google/dispositivos reais permanecem pendentes. Referências anteriores a Capacitor, APK e cliente OAuth Android ficam como histórico. Consulte os [requisitos vigentes](requisitos/REQUISITOS.md) e o [FE-01M revisado](organizacao/BACKLOG.md#fe-01m).

Documentação compartilhada do sistema de agendamento de consultas, a Situação de Aprendizagem (SA) de Desenvolvimento de Sistemas Web, Desenvolvimento de Sistemas Móveis e Desenvolvimento de Sistemas Distribuídos (SENAI).

Este repositório substitui a pasta do Google Drive. Requisitos, arquitetura, banco, contrato da API e backlog ficam aqui; o código fica nos repositórios de implementação.

**Prazo:** a tarefa da SA no AVA (Desenvolvimento de Sistemas Web) vence em 08/12/2026 às 00:00, ou seja, a entrega tem que sair até 07/12 às 23:59. O AVA aceita um envio só.

## Conteúdo

| Assunto | Arquivo |
|---|---|
| Requisitos (regras de negócio, funcionais e não funcionais) | [requisitos/REQUISITOS.md](requisitos/REQUISITOS.md) |
| Arquitetura e estrutura de pastas | [arquitetura/ARQUITETURA.md](arquitetura/ARQUITETURA.md) |
| Modelo de dados, migrações e decisões | [banco-de-dados/MODELO_DADOS.md](banco-de-dados/MODELO_DADOS.md) |
| Banco local e de produção (Neon) | [banco-de-dados/AMBIENTES.md](banco-de-dados/AMBIENTES.md) |
| Validação das restrições do banco | [banco-de-dados/validacao_restricoes.sql](banco-de-dados/validacao_restricoes.sql) |
| Contrato da API (OpenAPI) | [api/openapi.yaml](api/openapi.yaml) e [api/README.md](api/README.md) |
| Backlog do Trello, detalhado | [organizacao/BACKLOG.md](organizacao/BACKLOG.md) |

## Repositórios do projeto

| Repositório | Conteúdo |
|---|---|
| [`faculdade-ads-senai/agendamentos-sa-backend`](https://github.com/faculdade-ads-senai/agendamentos-sa-backend) | Backend Spring Boot e migrações do banco (privado; até 16/11 era `yuriOdsz/agendamentos-sa`) |
| `VictorKLing/frontend-agendamento` | Painel web e PWA exclusivo do paciente em `/app/`, no mesmo projeto React + Vite. Implementação local concluída; aceite externo pendente. Substitui o APK. |
| [`faculdade-ads-senai/agendamentos-sa-docs`](https://github.com/faculdade-ads-senai/agendamentos-sa-docs) | Esta documentação (pública; até 18/11 era `luisctorrens/agendamentos-sa-docs`) |

## Entrega integrada em 28/11/2026

O frontend completa os módulos REST documentados, com consulta/detalhes de médicos, cadastro profissional, convites, ações de consulta e Google Agenda dentro da Agenda. O painel exibe homes específicas de paciente e médico, autoria nos históricos e contagem total de notificações não lidas. A recuperação técnica de entregas Outbox não é exposta na interface.

O backend acrescenta histórico administrativo e a migração V12 de autoria de revogação de convites. A formatação de datas enviadas ao Google Agenda foi corrigida para sempre incluir os segundos. Sessão, login Google, CSRF, permissões e disponibilidade permanecem controlados pelo servidor.

Validação registrada: frontend com build/typecheck/lint aprovados, 18 testes unitários, 53 de regressão no navegador e 16 PWA no build de produção; backend com `mvn package`, 161 testes encontrados, 158 aprovados e 3 opcionais ignorados, sem falhas/erros. Simulações locais não equivalem a aceite em Google, banco de produção ou aparelho físico. [Conformidade atual](api/CONFORMIDADE.md).

Publicação é a próxima etapa: arquivos de deploy e roteiro Render/Vercel/Neon estão preparados, com Docker Java 21, Blueprint da API, saída Vercel v3 e proxy de mesma origem. A URL real do Render, variáveis privadas e domínio Production ainda precisam ser preenchidos; nenhuma infraestrutura foi criada ou publicada nesta entrega. [Roteiro de publicação](banco-de-dados/AMBIENTES.md#publicação-render-vercel-e-neon).

Referências dos commits locais de implementação que acompanham esta documentação:

| Repositório | Branch | Commit | Conteúdo |
|---|---|---|---|
| Frontend | `main` | `8739c8d6b2601b9f14dfc4527109b78d8c2e5638` | Módulos REST, homes, históricos, notificações e PWA do paciente |
| Backend | `master` | `ee78860b79e516cfade02e8c2bdc26da0477414f` | Históricos com autoria, V12, correção Calendar e testes |
| Backend | `master` | `07a5ec9` | Ajustes de desenvolvimento preexistentes, em commit separado |

Este registro identifica os commits locais; não comprova push, merge, atualização do quadro externo ou publicação em produção.

## Decisões históricas da versão 1

O grupo fechou as decisões técnicas em sala em 17/11/2026 (DEC-02 e DEC-03). Em resumo:

- Login só com a conta Google, para todos. Atualização solicitada em 21/11: cadastro por convite, Master automático e sessões OIDC; sem senha, JWT próprio ou login de teste.
- Perfis: `PACIENTE`, `MEDICO` e `ADMIN`. O administrador faz também o papel da recepcionista.
- Consulta de 30 a 60 minutos, definida pelo médico em cada janela da agenda.
- Notificações na caixa de entrada do app e do painel e por e-mail, com convite para a Google Agenda. Lembrete 24 horas antes. Sem push no celular.
- Paciente cancela ou reagenda até 24 horas antes; médico só cancela; administrador faz tudo. Motivo obrigatório no cancelamento.
- Backend: Yuri com os módulos 1, 3 e 5; Pierre com os módulos 2 e 4. API publicada no Render pelo Luís.

A tabela completa está em [Decisões da versão 1](banco-de-dados/MODELO_DADOS.md#decisões-da-versão-1-dec-02-e-dec-03).

A atualização de 21/11 está descrita nos [requisitos](requisitos/REQUISITOS.md#atualização-de-autenticação-solicitada-em-21112026), no [contrato 1.4.0](api/openapi.yaml) e na V5 do [modelo](banco-de-dados/MODELO_DADOS.md). O código foi conferido no checkout local do backend; merge, publicação, sincronização do Trello e validação com Google real não foram presumidos.

Estado implementado localmente para os pontos antes registrados em DEC-04:

- O médico utiliza o painel web; o PWA é exclusivo do paciente.
- ADMIN ou médico responsável conclui a consulta manualmente após o fim, com autoria e repetição idempotente.
- Painel e PWA compartilham o projeto React existente. O quadro externo não foi sincronizado por esta revisão local.

## Módulos do sistema

O enunciado divide o sistema em 6 módulos: 1 cadastro e autenticação, 2 agenda de profissionais, 3 agendamento de consultas, 4 histórico e consultas do paciente, 5 notificações e 6 aplicativo mobile. Cada equipe faz o sistema inteiro. No grupo, o Victor faz o front de todos os módulos, Yuri e Pierre dividem o backend e o Luís faz o banco de todos os módulos, o Trello e a documentação. A ligação de cada módulo com os cartões está no [backlog](organizacao/BACKLOG.md#módulos-do-enunciado).

## Como contribuir

- Mudança na documentação entra por PR, com commit no formato `docs: o que mudou`.
- Mudança no banco entra por nova migração no backend e é descrita no [modelo de dados](banco-de-dados/MODELO_DADOS.md) no mesmo dia.
- Mudança de rota, campo ou código de resposta da API entra primeiro no [contrato](api/openapi.yaml).
