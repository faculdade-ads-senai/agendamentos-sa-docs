## Conformidade vigente — entrega integrada 1.6.1 (28/11/2026)

Esta seção prevalece sobre as matrizes históricas abaixo. O painel agora consome as operações implementadas de médicos, agenda, bloqueios, disponibilidade, consultas, convites, notificações e Google Agenda, reutilizando cookies e CSRF. Filtros/rotas planejados não foram inventados. A recuperação administrativa da Outbox permanece no backend e não é exposta na interface.

| Entrega | Estado local | Limite de validação |
|---|---|---|
| Tipagens, serviços e páginas REST faltantes | Integrados; estados de carregamento, vazio, erro e permissões | API simulada nos testes de navegador; autorização verificada no backend |
| Home do paciente e do médico | Implementadas sobre dados/regras existentes | Sem prontuário, presença, faltas, convênio, triagem ou novas permissões |
| Históricos de consultas e convites | Campo aditivo `historico`, autoria e data; V12 registra revogação | Legados sem autor/data permanecem desconhecidos |
| Google Agenda | Controles dentro da Agenda do paciente; consentimento separado | Gateway simulado; datas com segundos explícitos; aceite Google real pendente |
| Notificações | Contagem por `totalElements`, atualização após leitura e consulta periódica | Apenas avisos internos; sem push |
| PWA em `/app/` | Manifesto/ícones, escopo restrito, cache estático, bloqueio offline e atualização por ação do usuário | Critérios de instalação em Edge; aceite HTTPS/aparelhos reais pendente |

Validação registrada: frontend com 18 testes unitários, 53 de regressão e 16 PWA aprovados, além de build/typecheck/lint. Backend: `mvn package` com 161 testes encontrados, 158 aprovados, 3 opcionais ignorados e nenhuma falha/erro. Login, callbacks e CSRF existentes foram preservados; testes simulados não comprovam retorno OAuth entre contextos de navegador em aparelho físico.

O contrato permanece 1.6.1 com campos aditivos de histórico; a migração V12 não modifica login ou permissões. A revisão anterior de compartilhamento do cliente OAuth não exigia migração; a autoria acrescentada posteriormente nesta entrega exige V12. Arquivos e roteiro de deploy Render/Vercel/Neon estão preparados, com proxy de mesma origem, saúde na rota existente e cache restrito a estáticos. Provisionamento, URLs finais e aceite real continuam pendentes. [Roteiro de publicação](../banco-de-dados/AMBIENTES.md#publicação-render-vercel-e-neon).

## Histórico — implementação do backend 1.6.1 anterior à integração do painel

Na revisão 1.6.1, SSO e Google Agenda compartilham GOOGLE_CLIENT_ID/GOOGLE_CLIENT_SECRET. Login continua sem escopo Calendar; consentimento, callback e armazenamento de refresh tokens permanecem separados. Conexões do cliente anterior exigem reconexão. A desconexão mantém revogação no Google e sessão HTTP local, mas pode exigir novo consentimento em login futuro. Não há mudança de endpoints/DTOs nem migração de banco.

Esta seção substitui os estados históricos de módulos ausentes nas tabelas abaixo. Contratos foram ampliados com justificativas: cadastro médico completo atômico ou vínculo de usuário existente; usuarioId na resposta profissional; conclusão manual; Google Agenda opcional; reprocessamento operacional. Senha/JWT não são restaurados.

| Módulo | Operações | Persistência/autorização | Situação |
|---|---|---|---|
| Médicos | GET/POST coleção; GET/PATCH ID | Usuario central, CRM/UF únicos; escrita ADMIN | Implementado |
| Agenda | GET/PUT por médico | Janelas 30–60 min; PUT ADMIN; preserva consultas | Implementado |
| Bloqueios | GET/POST/DELETE | ADMIN; motivo obrigatório; exclusão lógica; conflito 409 | Implementado |
| Disponibilidade | GET por médico/data | Sessão; agenda, bloqueios, consultas, estado/fuso | Implementado |
| Agendamentos | POST/GET coleção, GET me/ID, PATCH reagendamento/cancelamento | Propriedade, prazo, ativação Google, locks e GiST | Implementado |
| Conclusão | PATCH agendamentos/{id}/conclusao | ADMIN/médico responsável após fim; auditada/idempotente | Implementado |
| Notificações | GET me; PATCH leitura | Proprietário; deduplicação e lembretes internos | Implementado |
| Google Agenda | GET status/conectar/callback; DELETE conexão; POST reprocessamento | PACIENTE; OAuth separado, criptografia, Outbox | Implementado; validação real Google externa |
| Outbox | POST admin/outbox/{entregaId}/reprocessamento | ADMIN; somente falha terminal; CSRF | Implementado |

São 18 operações de negócio originais + conclusão + cinco operações Google + reprocessamento administrativo = 25 novas operações. Escritas exigem CSRF; paginação segue o formato já existente. Google não fornece disponibilidade. Convites e login existentes são preservados. O frontend não foi modificado nesta entrega.

Divergências anteriores: MedicoRequest não incluía os dados pessoais agora obrigatórios (contrato incompleto); nome profissional duplicava Usuario e alteração de email ignorava vínculo Google (backend incompatível, corrigido); regras antigas de email/.ics foram substituídas pela decisão de notificações somente internas e integração Calendar opcional. O histórico abaixo permanece para rastreabilidade, não descreve o estado 1.6.0. [Guia atual](GUIA-CONSUMO-1.6.md).

## Histórico — dados pessoais 1.5.0

| Operação | Contrato atual | Backend/frontend |
|---|---|---|
| POST /usuarios | ADMIN + CSRF; dadosPessoais obrigatório para todos os perfis: cpf/dataNascimento, telefone/endereco opcionais | Implementados |
| PUT /usuarios/{id} | ADMIN + CSRF; dadosPessoais omitido preserva; enviado substitui conjunto completo | Implementados |
| GET /usuarios/{id}/dados-pessoais | ADMIN; consulta completa de qualquer usuário | Implementados |
| GET /usuarios/me/dados-pessoais | Sessão; apenas proprietário pelo sub Google | Implementados |
| PATCH /usuarios/me | Nome obrigatório; contato opcional; rejeita CPF/nascimento/email/perfil/estado | Implementados |
| UsuarioResponse/listagens/auth | Somente cadastroCompleto adicional; sem CPF/nascimento/contato | Implementados |

CPF/nascimento eram ausentes tanto do código quanto dos contratos; classificação: contrato incompleto frente aos novos requisitos. Não foi comprovada remoção histórica. V7 preserva dados/IDs e permite regularização sem bloqueio de legados. [Regras completas](DADOS-PESSOAIS.md). As linhas históricas abaixo devem ser lidas com estas alterações.

# Conformidade da integração — 22/11/2026

## Diagnóstico e decisões

Inspeção durante a integração: o OpenAPI 1.3.0 ainda descrevia JWT, senha e troca de idToken; requisitos e guias do backend já descreviam OIDC/sessão/convites. Classificação: **documentação desatualizada**. A arquitetura OIDC atual substitui esses contratos legados; não serão restaurados.

O OpenAPI e a instrução atual definem ADMIN/MEDICO/PACIENTE; enum Java, V5 e guias recentes usavam ADMINISTRADOR. Classificação: **backend incompatível com o contrato**. A correção será uma V6 que renomeia o valor preservando registros e vínculos; V1–V5 permanecem intactas. RECEPCIONISTA só existe no histórico e nas migrações que convertem dados antigos.

O frontend original enviava Bearer, dependia de sessionStorage, exigia senha e usava mock fixo. Classificação: **frontend incompatível com o contrato atual**. Os scripts de testes apontavam para arquivos ausentes.

Falhas OAuth retornavam JSON no navegador. O retorno seguro à tela inicial e o código de rejeição CSRF eram **comportamentos não documentados/contrato incompleto**, agora registrados no OpenAPI atualizado.

## Matriz de endpoints

Todos os caminhos REST abaixo têm prefixo `/api/v1`, exceto onde indicado. Escritas exigem CSRF; paginação começa em 0, size 1–100 (padrão 20). P representa `content,page,size,totalElements,totalPages`. U representa UsuarioResponse: `id,nome,email,perfil,ativo,criadoEm,atualizadoEm,statusCadastro,master,ativadoEm`. Identidade Google não é exposta.

| Funcionalidade | Endpoint documentado | Método | Request DTO/parâmetros | Response | Autenticação | Permissão | Backend local | Frontend final | Divergências/limites |
|---|---|---|---|---|---|---|---|---|---|
| Iniciar Google | `/oauth2/authorization/google` (raiz) | GET | — | 302 Google | Pública | Todos | Implementado | Integrado | Navegação completa |
| Callback | `/login/oauth2/code/google` (raiz) | GET | code/state do Google | 302 frontend | OIDC | Identidade autorizada | Implementado | Retorno e bootstrap | Falha: auth_error=login_failed |
| Sessão | `/auth/me` | GET | — | 200 U / 401 | Sessão | Todos ativos/ativados | Implementado | Integrado | Sem medicoId; não inventar campo |
| Estado | `/auth/status` | GET | — | 200 autenticado:boolean | Pública | Todos | Implementado | Bootstrap usa me | Não requer segunda consulta |
| CSRF | `/auth/csrf` | GET | — | headerName,token | Pública | Todos | Implementado | Integrado | Token em memória |
| Logout | `/auth/logout` | POST | Sem corpo + CSRF | 204 / 403 | Sessão/CSRF | Todos | Implementado | Integrado | Invalida no servidor |
| Listar usuários | `/usuarios` | GET | page,size,sort | 200 P de U | Sessão | ADMIN | Implementado | Integrado | perfil/busca continuam planejados |
| Criar usuário | `/usuarios` | POST | nome,email,perfil | 201 U + Location | Sessão | ADMIN | Implementado | Integrado | Sem senha; cadastro pendente |
| Consultar usuário | `/usuarios/{id}` | GET | id | 200 U / 404 | Sessão | ADMIN | Implementado | Integrado | — |
| Editar usuário | `/usuarios/{id}` | PUT | nome,email,perfil,ativo | 200 U / 409 | Sessão | ADMIN | Implementado | Integrado | Master, próprio perfil e e-mail vinculado protegidos |
| Inativar | `/usuarios/{id}` | DELETE | id | 204 / 409 | Sessão | ADMIN | Implementado | Integrado | Sem exclusão física |
| Próprio cadastro | `/usuarios/me` | GET/PATCH | PATCH: nome | 200 U | Sessão | Todos | Implementado | Integrado | E-mail somente leitura |
| Emitir convite | `/usuarios/{id}/convites` | POST | Sem corpo | 201 ConviteResponse com link | Sessão | ADMIN | Implementado | Integrado | Reemissão revoga anteriores |
| Histórico de convites | `/usuarios/{id}/convites` | GET | id | Lista ConviteResponse, link=null | Sessão | ADMIN | Implementado | Não utilizado | Fora das telas solicitadas |
| Revogar convite | `/usuarios/{id}/convites/{conviteId}` | DELETE | IDs | 204 / 409 | Sessão | ADMIN | Implementado | Não utilizado | Fora das telas solicitadas |
| Abrir convite | `/convite/{token}` (raiz) | GET | Token de uso único | 302 OAuth ou frontend com invite_invalid | Pública | Conta convidada | Implementado | Link completo | Link não persistido no navegador |
| Médicos | `/medicos`, `/medicos/{id}` | GET/POST/PATCH | MedicoRequest/AtualizarMedicoRequest; page,size,ativo,especialidade | P/MedicoResponse | Sessão | Leitura autenticada; escrita ADMIN | Ausente | Telas/serviços preservados | Contrato planejado, não implementar módulo neste trabalho |
| Agenda semanal | `/medicos/{id}/agenda` | GET/PUT | janelas: diaSemana,horaInicio,horaFim,duracaoMinutos | AgendaMedicoResponse | Sessão | Leitura autenticada; escrita ADMIN | Ausente | Preservado | Código citado no contrato em outra branch, não neste checkout |
| Bloqueios | `/medicos/{id}/bloqueios`, `/{bloqueioId}` | GET/POST/DELETE | inicio,fim,motivo | Lista/BloqueioAgendaResponse/204 | Sessão | ADMIN | Ausente | Preservado | Módulo pendente no checkout |
| Disponibilidade | `/medicos/{id}/horarios-disponiveis` | GET | data | Lista inicio,fim | Sessão | Todos | Ausente | Preservado | Módulo pendente no checkout |
| Agendamentos | `/agendamentos` | GET/POST | GET filtros de período/médico/paciente/status; POST medicoId,inicio,pacienteId opcional | P/AgendamentoResponse | Sessão | Listar ADMIN; criar ADMIN/PACIENTE | Ausente | Preservado | Módulo planejado |
| Consultas próprias | `/agendamentos/me`, `/agendamentos/{id}` | GET | page,size,status ou id | P/AgendamentoResponse | Sessão | Dono/médico; ADMIN consulta por ID | Ausente | Preservado | Módulo planejado |
| Alterar consulta | `/agendamentos/{id}/cancelamento`, `/reagendamento` | PATCH | motivo; inicio,motivo opcional | AgendamentoResponse | Sessão | Regras de propriedade e prazo DEC-03 | Ausente | Preservado | Módulo planejado |
| Notificações | `/notificacoes/me`, `/notificacoes/{id}/leitura` | GET/PATCH | page,size,somenteNaoLidas | P/204 | Sessão | Próprio usuário | Ausente | Preservado | Módulo planejado |

Não existe endpoint separado de pacientes: a listagem administrativa usa usuários. Rotas ausentes continuam reportando falha real, sem fallback silencioso para mocks. A matriz descreve implementação no código, não validação com Google ou banco de produção.
