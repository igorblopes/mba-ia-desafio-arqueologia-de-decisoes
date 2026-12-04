# Engenharia reversa da arquitetura no HEAD

## 1. Objetivo e escopo

Reconstruir a arquitetura efetivamente observável no HEAD fixado, em abordagem as-is, sem propor melhorias, corrigir código ou produzir o HLD/C4 definitivos.

## 2. Metodologia aplicada

Foram consultados o índice e as ADRs, a transferência do Passo 14, árvore Git, manifestos/lock, Docker/Compose, rotas, configurações, migrations, models, controllers, serviços, middleware, jobs, comandos, eventos, listeners e testes. As conclusões foram classificadas como confirmadas, parciais ou desconhecidas.

## 3. Referência exata do HEAD

- `HEAD_COMMIT`: `89ba715711ffdee5c84a49b252d315845ce307cb`.
- Branch: `main`.
- Commit: `docs: consolidate ADR index timeline and architectural decision graph`.
- Data do commit: 2026-12-04 11:59:07 -0300.
- `BASE_COMMIT`: `683762ff17c93179b597bb06c703a80d82d82d06`.
- Repositório não shallow; BASE_COMMIT é ancestral do HEAD.
- Árvore inicial limpa; não houve alteração fora de `docs/adrs` antes da investigação.

## 4. Estrutura do repositório

O HEAD contém `app/` (62 arquivos), `config/` (18), `database/` (32), `docker/` (6), `routes/` (4), `resources/`, `tests/` (22), `public/`, manifestos Composer, documentação e contexto. A estrutura física foi usada como pista, e as responsabilidades foram confirmadas pelo código.

## 5. Stack tecnológica

| Tecnologia | Versão | Finalidade | Evidências | Situação |
|---|---|---|---|---|
| PHP | ^8.2; imagem 8.2.34 FPM | Runtime | composer/Dockerfile | Utilizada |
| Laravel | ^10.10; lock 10.50.3 | Framework web/API/CLI | composer files | Utilizada |
| PostgreSQL | imagem 16.15 Alpine | Persistência relacional | Compose/config/database | Configurada |
| Redis | imagem 7.2.16 Alpine | Cache, sessão e fila | Compose/configs | Configurada |
| Sanctum | 3.3.3 | Tokens API | composer, config, rotas | Utilizada |
| Flysystem S3 | 3.35.3 | Armazenamento de anexos | composer/config/código | Utilizada |
| Predis | 2.4.1 | Cliente Redis | composer/config | Utilizada |
| Guzzle | 7.15.5 | Dependência HTTP declarada | composer.lock | Declarada; chamadas observadas via Http facade |
| Sentry Laravel | 4.29.0 | Captura de erros/tracing condicional | composer, Handler/config | Integrada condicionalmente |
| PHPUnit | 10.5.66 | Testes | composer.lock/phpunit.xml | Utilizada pelos testes |

Não foi encontrado `package.json`; não há pipeline frontend Node no HEAD investigado.

## 6. Fronteiras do sistema

Horalis é uma aplicação Laravel que concentra painel web, API v1, domínio de agendamento, tenancy, lembretes, anexos e persistência. Browser/usuário de clínica e consumidor externo da API ficam fora da fronteira. WhatsApp Cloud, Twilio, S3 e Sentry são integrações externas ou serviços configuráveis; sua implementação interna não está no repositório.

## 7. Atores externos

| Ator | Responsabilidade | Interface | Evidências |
|---|---|---|---|
| Usuário de clínica | Acessar painel de agenda, pacientes, profissionais e anexos | Web com sessão | EV-HEAD-013, modelos/rotas |
| Paciente | Autenticar e consultar/criar/cancelar agendamentos | API v1 com Sanctum | EV-HEAD-012, 014 |
| Operador agendado | Processo automático de lembretes | Scheduler/worker | EV-HEAD-018 |

O campo `papel` existe no usuário e há `ehAdmin()`, mas não foi encontrado enforcement por papel em middleware, policy ou rota; isso é limitação do HEAD, não criação de um ator adicional.

## 8. Sistemas externos

| Sistema | Finalidade | Direção/protocolo | Evidências | Limitação |
|---|---|---|---|---|
| Consumidor externo/mobile | Consumir API de pacientes | HTTP/JSON `/api/v1` | EV-HEAD-012, 029 | Implementação não presente |
| WhatsApp Cloud | Mensagens template | HTTPS Graph API | EV-HEAD-019/020 | Entrega real desconhecida; default local é log |
| Twilio | SMS | HTTPS form + Basic Auth | EV-HEAD-019/020 | Credenciais/uso produtivo desconhecidos |
| S3 compatível | Anexos/URLs temporárias | S3/Flysystem HTTP | EV-HEAD-017 | Compose usa S3Mock; produção desconhecida |
| Sentry | Erros/tracing | SDK configurável | EV-HEAD-023 | DSN vazio no exemplo |

## 9. Infraestrutura de execução

Compose declara `nginx`, `app`, `worker`, `scheduler`, `postgres`, `redis` e `s3`. O Nginx escuta a porta 8080 do host e encaminha FastCGI para `app:9000`. O app depende de Postgres, Redis e S3; health check depende de `/tmp/horalis-pronto`. O entrypoint aguarda banco, roda migrations e seed e cria o marcador.

## 10. Containers arquiteturais

| Container | Tecnologia | Responsabilidade | Comunicação | Evidências |
|---|---|---|---|---|
| CONT-001 Aplicação web/API | Laravel/PHP-FPM 8.2 | Rotas, domínio, persistência e integrações | FastCGI, PDO, Redis, HTTP/S3 | EV-HEAD-004–009, 012–023 |
| CONT-002 Worker | Mesmo app image; `queue:work redis` | Executar jobs de lembretes | Redis e HTTP/log | EV-HEAD-009, 018–020 |
| CONT-003 Scheduler | Mesmo app image; `schedule:work` | Disparar enfileiramento periódico | App/Redis | EV-HEAD-006, 018 |
| CONT-004 Nginx | nginx:1.27.5-alpine | Proxy/rewrite/arquivos públicos | HTTP e FastCGI | EV-HEAD-004 |
| CONT-005 PostgreSQL | postgres:16.15-alpine | Banco relacional | PDO/PostgreSQL | EV-HEAD-007, 011 |
| CONT-006 Redis | redis:7.2.16-alpine | Fila, cache e sessão | Redis protocol | EV-HEAD-008/009 |
| CONT-007 S3 | adobe/s3mock:4.7.0 no Compose | Armazenamento de anexos | S3/HTTP | EV-HEAD-006, 017 |

Docker container e container C4 não são tratados como sinônimos: worker e scheduler são processos separados no Compose, mas compartilham a aplicação e a imagem.

## 11. Comunicação entre containers

| Origem | Destino | Interação | Protocolo/tecnologia | Limitações |
|---|---|---|---|---|
| Cliente | Nginx | Requisições web/API | HTTP | TLS/proxy externo desconhecido |
| Nginx | Aplicação | Execução PHP | FastCGI | Configuração externa desconhecida |
| Aplicação/worker | PostgreSQL | Queries/migrations | PDO PostgreSQL | Pooling não evidenciado |
| Aplicação/worker | Redis | Cache, sessão, fila | Redis/Predis | HA não evidenciado |
| Aplicação | S3 | Upload/temporary URL | S3/Flysystem | Produção não comprovada |
| Worker | WhatsApp/Twilio | Envio de lembretes | HTTPS | Entrega externa não comprovada |

## 12. Componentes internos

| Componente | Responsabilidade | Dependências | Arquivos principais | Evidências |
|---|---|---|---|---|
| COMP-001 Entrada web/API | Rotas e controllers | Middleware, domínio, Eloquent | `routes/`, `app/Http/Controllers/` | EV-HEAD-012/013 |
| COMP-002 Auth/tenancy | Sessão, Sanctum e contexto tenant | User/Paciente/Tenant, scopes | `config/auth.php`, `AuthController.php`, `Tenancy/` | EV-HEAD-010, 014/015 |
| COMP-003 Agenda | Disponibilidade, conflitos e bloqueios | Models de agenda | `app/Agenda/Disponibilidade.php` | EV-HEAD-021, 027 |
| COMP-004 Persistência | Models, relações e migrations | PostgreSQL/Eloquent | `app/Models/`, `database/migrations/` | EV-HEAD-007, 011 |
| COMP-005 Lembretes | Scheduler, job, canais e fallback | Redis, HTTP, config | `Console/Commands/`, `Jobs/`, `Lembretes/` | EV-HEAD-018–020, 026 |
| COMP-006 Anexos | Upload, metadados e URLs | S3, Anexo/Agendamento | `Anexos/`, `AnexoController.php` | EV-HEAD-017 |
| COMP-007 Segurança de dados | Criptografia e HMAC CPF | APP_KEY/config | `Criptografia/`, models, command | EV-HEAD-016 |
| COMP-008 Eventos de domínio | Log/status e lista de espera | Event dispatcher, Models | `Events/`, `Listeners/` | EV-HEAD-022 |
| COMP-009 Operação | Health, migrations, seed, relatórios | Artisan, DB | `docker/entrypoint.sh`, `Console/Commands/` | EV-HEAD-024 |
| COMP-010 Observabilidade | Logs e Sentry condicional | Monolog/Sentry | `Handler.php`, `config/logging.php`, `config/sentry.php` | EV-HEAD-023 |

## 13. Distribuição de responsabilidades

O container de aplicação concentra apresentação, API, regras de domínio, persistência e integração. Worker e scheduler isolam tempo de processamento, mas reutilizam o mesmo código. PostgreSQL, Redis e S3 são dependências de infraestrutura. Não foi encontrada separação em serviços independentes ou arquitetura hexagonal formal.

## 14. Dependências internas

Rotas dependem de controllers; controllers dependem de models e serviços (`Disponibilidade`, storage); models dependem de Eloquent e traits de tenancy; lembretes dependem de fila, fábrica e canais; eventos conectam alteração de status a listeners. A resolução de `CanalLembrete` ocorre por binding em `AppServiceProvider`.

## 15. Interfaces públicas

Web: `/health`, login/logout, agenda, agendamentos, anexos, pacientes, profissionais e lista de espera. API: `POST /api/v1/auth/token`, `GET /api/v1/horarios`, `GET/POST /api/v1/agendamentos` e `DELETE /api/v1/agendamentos/{id}`. As rotas protegidas usam `auth:sanctum` e `tenant`.

## 16. Fluxos web

1. Cliente acessa Nginx; Laravel aplica grupo web, sessão/CSRF e autenticação.
2. Rotas protegidas passam por `IdentificarTenant`, que carrega o tenant do usuário e popula `TenantContext`.
3. Controllers consultam models com `TenantScope`, validam entradas e persistem alterações.
4. Upload de anexo grava no S3 e cria metadados `Anexo`; acesso produz URL temporária.

## 17. Fluxos da API

1. Paciente envia email, senha, clínica e dispositivo para emitir token Sanctum.
2. Rotas autenticadas carregam paciente, tenant e escopo.
3. Consulta de horários usa `Disponibilidade`.
4. Criação de agendamento valida dados, bloqueia o profissional em transação, verifica conflito/horário e cria o registro; cancelamento altera status.

## 18. Fluxos assíncronos e automatizados

O scheduler executa `lembretes:enfileirar` a cada dez minutos sem sobreposição. O comando seleciona agendamentos ativos nas próximas 24 horas e usa `Cache::add` para deduplicação curta. O worker processa `EnviarLembreteAgendamento` na fila `notificacoes`; o job possui três tentativas, timeout e backoff. Alteração de status dispara listeners síncronos conforme o provider.

## 19. Arquitetura de persistência

PostgreSQL é o banco relacional central. Eloquent mapeia tenants, usuários, pacientes, profissionais, serviços, disponibilidade, bloqueios, agendamentos, anexos e lista de espera. Migrations adicionam tokens Sanctum, tenancy global, CPF hash, opt-in WhatsApp e campos de agenda.

## 20. Modelo de dados

- `Tenant` possui muitos `User` e fornece timezone.
- `User`, `Paciente`, `Agendamento`, `Anexo`, `Profissional`, `Servico`, `Disponibilidade`, `Bloqueio` e `ListaEspera` carregam `tenant_id` quando aplicável.
- `Paciente` possui muitos agendamentos; `Agendamento` pertence a paciente, profissional e serviço e possui anexos.
- `ListaEspera` relaciona paciente, profissional/serviço opcionais e data desejada.
- `personal_access_tokens` sustenta tokens de paciente.

## 21. Autenticação

Web usa guard `session` e modelo `User`. API usa endpoint de token e `Laravel Sanctum` no modelo `Paciente`, com middleware `auth:sanctum`. A expiração global Sanctum está nula; a migration adiciona `expires_at`, mas o código/configuração não demonstra uma política efetiva de expiração.

## 22. Autorização

Autenticação e tenancy são aplicadas nas rotas. O modelo `User` possui papéis `admin`, `recepcao` e `profissional` e método `ehAdmin`, mas não foram encontrados policies, Gates ou middleware aplicando esses papéis às operações. O alcance real da autorização por perfil é, portanto, uma limitação/risk do HEAD.

## 23. Isolamento entre clientes

`IdentificarTenant` deriva tenant do usuário autenticado; `TenantContext` é singleton por request; `BelongsToTenant` registra global scope e preenche `tenant_id` na criação. Controllers também aplicam filtros explícitos em validações. Testes de feature verificam isolamento entre clínicas.

## 24. Segurança arquitetural

Há sessão, CSRF web, Sanctum, proxy confiável, validação de entrada, criptografia Laravel para CPF/notas, HMAC SHA-256 para busca de CPF, casts hashed para senhas e URLs temporárias de anexos. O `.env.example` contém valores de desenvolvimento fixos e placeholders de integração; isso não prova exposição produtiva, mas é risco de configuração.

## 25. Escalabilidade

A separação de Nginx, PHP-FPM, worker e scheduler permite processos independentes no Compose; Redis fornece estado compartilhado de fila/cache/sessão. Não há evidência de autoscaling, balanceamento efetivo, pooling, limites de capacidade ou deployment produtivo.

## 26. Resiliência

Jobs possuem retries/backoff/timeout; fallback tenta outro canal quando o anterior aceita e falha; o agendamento usa transação e lock do profissional; Compose possui health checks para Postgres/Redis e app. Não há evidência de circuit breaker, DLQ customizada, failover de banco ou garantia de entrega externa.

## 27. Observabilidade

Há logging Monolog, logs de falha de fallback, logs de alteração de status, health endpoint e marcador de prontidão. Sentry está integrado ao handler/configuração, mas seu uso depende de DSN. Não foram encontradas métricas, tracing efetivamente configurado ou dashboards no repositório.

## 28. Configurações operacionais

Compose usa imagens versionadas, volume Postgres, `public` montado no Nginx, health checks, limite de upload de 20 MB no Nginx e entrypoint que executa migrations/seed. Os drivers locais de WhatsApp/SMS são `log` no exemplo; a configuração efetiva externa não está disponível.

## 29. Testes utilizados como evidências

Há 22 arquivos em `tests/`, cobrindo autenticação web/API, tenancy, isolamento, disponibilidade, agendamentos, lembretes, fallback, criptografia, anexos, health e relatório de faltas. Os testes foram usados como evidência estática; não foi executada a aplicação nem uma suíte contra ambiente externo nesta etapa.

## 30. Validações experimentais

Foi executado `docker compose config --quiet`, com saída 0, confirmando a sintaxe e a resolução estática do Compose. Não foram executadas migrations contra ambiente existente, chamadas reais a provedores, nem testes intrusivos.

## 31. Riscos arquiteturais

1. Autorização por papel não aplicada nas rotas observadas.
2. Migrations e seed executados no entrypoint quando `php-fpm` inicia.
3. Drivers default de mensagens são `log`; vigência de provedores depende de configuração externa.
4. S3Mock representa desenvolvimento; produção não é demonstrada.
5. Expiração/revogação efetiva de tokens não está comprovada.
6. Falta de métricas/tracing observáveis no repositório.
7. Estado compartilhado depende de Redis/PostgreSQL sem HA comprovado.

## 32. Correlação com as ADRs

| ADR | Status | Mecanismo | Situação no HEAD | Evidências | Aplicável ao HLD |
|---|---|---|---|---|---|
| ADR-001 | Accepted | Monólito Laravel/Blade | Confirmado | EV-HEAD-001/002/013 | Sim |
| ADR-002 | Superseded | Schema por clínica | Não observado como mecanismo ativo | EV-HEAD-010/011; migrations atuais | Não; registrar histórico |
| ADR-003 | Accepted | Redis/fila/worker | Confirmado | EV-HEAD-009/018/026 | Sim |
| ADR-004 | Accepted | Abstração de canais | Confirmado | EV-HEAD-019/020 | Sim |
| ADR-005 | Accepted | API `/api/v1` | Confirmado | EV-HEAD-012 | Sim |
| ADR-006 | Accepted | Sanctum | Confirmado | EV-HEAD-014/021 | Sim |
| ADR-007 | Accepted | Processos/health check | Confirmado no Compose | EV-HEAD-004/006/024 | Sim, com limite de produção |
| ADR-008 | Accepted | S3/Redis | Configurado e usado no código; execução externa desconhecida | EV-HEAD-008/017 | Sim, condicional |
| ADR-009 | Accepted | Criptografia/hash | Confirmado | EV-HEAD-016 | Sim |
| ADR-010 | Accepted | `tenant_id`/scope | Confirmado | EV-HEAD-010/011/023 | Sim |
| ADR-011 | Accepted | WhatsApp/fallback SMS | Confirmado no código; default local log | EV-HEAD-019/020/030 | Sim, condicional |
| ADR-012 | Accepted | Disponibilidade compartilhada | Confirmado | EV-HEAD-021/027 | Sim |

## 33. Divergências entre ADRs e HEAD

ADR-002 é histórica e substituída: o HEAD usa `tenant_id`, não schema por clínica. ADR-007/008 descrevem mecanismos configurados e Compose, mas não provam produção. ADR-011 demonstra integração e fallback, não entrega real. ADR-006 demonstra Sanctum, mas não políticas completas de revogação. Nenhuma ADR foi alterada para eliminar essas diferenças.

## 34. Mecanismos históricos excluídos

O mecanismo de schema por clínica e middleware `DefinirSchemaTenant` não está no HEAD atual; a arquitetura observada usa tabelas públicas com `tenant_id`. O experimento Scout/Meilisearch foi descartado e não aparece como componente atual. Não há pipeline Node/frontend histórico no HEAD.

## 35. Matriz de evidências

A matriz detalhada está em [matriz-de-evidencias-do-head.md](../evidencias/matriz-de-evidencias-do-head.md), com 30 evidências `EV-HEAD-001..030`.

## 36. Preparação das informações para o HLD

[preparacao-do-hld.md](preparacao-do-hld.md) contém as dez seções exigidas, evidências, ADRs aplicáveis e pendências. Todas possuem informação estática suficiente ou limitação explícita.

## 37. Preparação das informações para o C4

[preparacao-dos-diagramas-c4.md](preparacao-dos-diagramas-c4.md) prepara níveis 1, 2 e 3 com elementos, relações, protocolos e limitações. Os diagramas oficiais não foram produzidos.

## 38. Auditoria de cobertura

Foram cobertas as perspectivas de estrutura, stack, fronteiras, atores, externos, infraestrutura, containers, comunicação, componentes, interfaces, fluxos, persistência, segurança, escalabilidade, resiliência, observabilidade, riscos, ADRs e preparação HLD/C4. Não há container ou fluxo relevante identificado nas fontes consultadas sem investigação ou limitação registrada.

## 39. Auditoria adversarial

A revisão procurou componentes presumidos apenas por convenção Laravel, produção confundida com Compose, mobile tratado como interno, autorização por papel presumida, entrega de provedores presumida, segurança sem código e mecanismos históricos apresentados como atuais. Essas extrapolações foram evitadas ou registradas como limites/riscos.

## 40. Erros reais da IA identificados

Nenhum erro novo foi identificado durante a engenharia reversa. Permanecem registrados ERRO-001..ERRO-004; ERRO-004 foi corrigido durante o Passo 14 antes desta investigação.

## 41. Limitações e informações desconhecidas

Não há confirmação de produção, deploy, volumes reais, autoscaling, HA, observabilidade externa, provedores configurados, uso do mobile, expiração efetiva de tokens ou aplicação de papéis. A investigação é estática e baseada no conteúdo versionado do HEAD.

## 42. Checklist de conclusão

- [x] HEAD e BASE_COMMIT fixados.
- [x] Estrutura, stack, fronteiras, atores e externos investigados.
- [x] Containers e comunicação inventariados.
- [x] Componentes, interfaces e fluxos mapeados.
- [x] Persistência, segurança, tenancy e autenticação investigados.
- [x] Escalabilidade, resiliência e observabilidade avaliadas sem garantias inventadas.
- [x] ADRs correlacionadas ao HEAD.
- [x] Matriz de evidências produzida.
- [x] Preparação do HLD e C4 produzida.
- [x] Compose validado estaticamente.
- [x] HLD e diagramas C4 oficiais não produzidos.
- [x] Transferência para o Passo 16 preparada.

## Parecer final

**CONCLUÍDO.** A engenharia reversa estática do HEAD foi realizada com rastreabilidade suficiente para a elaboração posterior do HLD e dos diagramas C4. As limitações operacionais estão explicitadas e não foram convertidas em fatos.

## Validação do HLD — Passo 17

O HLD foi confrontado com este inventário e com o código do HEAD. Os 7 containers, 10 componentes e 30 evidências permanecem correspondentes; a auditoria corrigiu somente um link documental de ADR.
