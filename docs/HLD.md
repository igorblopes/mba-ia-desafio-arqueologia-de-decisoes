# High Level Design — Horalis

> Referência arquitetural: `HEAD_COMMIT=89ba715711ffdee5c84a49b252d315845ce307cb`  
> BASE_COMMIT: `683762ff17c93179b597bb06c703a80d82d82d06`  
> Escopo: arquitetura atual (as-is), reconstruída a partir do código e da configuração versionados.

Este documento descreve a implementação observada no HEAD. Não é uma proposta de arquitetura futura, não substitui as ADRs e não presume implantação em produção quando apenas o Compose, a configuração ou os testes estão disponíveis.

## 1. Objetivo técnico

A Horalis é uma aplicação web/API para apoiar o agendamento de clínicas. Sua fronteira contém o painel web, a API v1 para pacientes, regras de disponibilidade e agendamento, persistência relacional, tenancy por clínica, lembretes, anexos, autenticação e processamento operacional.

O sistema oferece:

- painel web autenticado para agenda, pacientes, profissionais, anexos e lista de espera;
- API REST versionada em `/api/v1` para autenticação de pacientes, consulta de horários e agendamentos;
- cálculo de horários livres, conflitos, bloqueios e feriados;
- processamento assíncrono de lembretes por Redis e worker;
- armazenamento de anexos por uma interface S3;
- isolamento lógico por `tenant_id` e escopo global Eloquent.

Nginx, PostgreSQL, Redis, S3, WhatsApp Cloud, Twilio e Sentry são dependências de execução ou integração, não partes da implementação interna da aplicação. O consumidor externo da API/mobile não está presente no repositório. Evidências: [EV-HEAD-001](adrs/evidencias/matriz-de-evidencias-do-head.md), [EV-HEAD-012](adrs/evidencias/matriz-de-evidencias-do-head.md), [EV-HEAD-029](adrs/evidencias/matriz-de-evidencias-do-head.md).

## 2. Arquitetura geral

### Estilo e organização

O HEAD implementa um monólito Laravel/PHP com apresentação web e API no mesmo container de aplicação. Processos de web/API, worker e scheduler são separados operacionalmente no Docker Compose, mas compartilham a mesma imagem e o mesmo código da aplicação. A persistência e os serviços de estado são externos ao processo PHP.

Essa classificação decorre das rotas, controllers, models, configurações e Compose observados; não há evidência de serviços independentes ou de uma arquitetura hexagonal formal. Evidências: [EV-HEAD-002](adrs/evidencias/matriz-de-evidencias-do-head.md), [EV-HEAD-004](adrs/evidencias/matriz-de-evidencias-do-head.md), [EV-HEAD-006](adrs/evidencias/matriz-de-evidencias-do-head.md).

### Stack tecnológica

| Tecnologia | Versão identificada | Responsabilidade | Evidência |
|---|---|---|---|
| PHP/FPM | 8.2.34 na imagem; `^8.2` declarada | Runtime da aplicação | `docker/Dockerfile`, `composer.json` |
| Laravel | 10.50.3 resolvida; `^10.10` declarada | Framework web, API, CLI e ORM | `composer.lock` |
| PostgreSQL | 16.15 Alpine no Compose | Banco relacional | `docker-compose.yml`, `config/database.php` |
| Redis/Predis | Redis 7.2.16; Predis 2.4.1 | Fila, cache e sessão | Compose, `composer.lock`, configs |
| Sanctum | 3.3.3 | Tokens da API | Composer, config, rotas |
| Flysystem S3 | 3.35.3 | Anexos e URLs temporárias | Composer, filesystem e serviço |
| Nginx | 1.27.5 Alpine | Proxy e arquivos públicos | Compose, `docker/nginx/default.conf` |
| Sentry Laravel | 4.29.0 | Captura condicional de erros/tracing | Composer, Handler/config |

Não há `package.json` no HEAD; não foi documentado pipeline frontend Node ativo.

### Containers arquiteturais

| Container | Tecnologia | Responsabilidade | Comunicação | Evidências |
|---|---|---|---|---|
| Aplicação web/API | Laravel/PHP-FPM 8.2 | Rotas, domínio, persistência e integrações | FastCGI, PDO, Redis, S3, HTTPS | EV-HEAD-004, 007, 012 |
| Worker | Mesmo app image; `queue:work redis` | Executar jobs de lembrete | Redis, HTTPS, logs | EV-HEAD-009, 018 |
| Scheduler | Mesmo app image; `schedule:work` | Disparar enfileiramento periódico | Aplicação/Redis | EV-HEAD-006, 018 |
| Nginx | nginx:1.27.5-alpine | Receber HTTP e encaminhar PHP | HTTP/FastCGI | EV-HEAD-004 |
| PostgreSQL | postgres:16.15-alpine | Persistência relacional | PDO/PostgreSQL | EV-HEAD-007, 011 |
| Redis | redis:7.2.16-alpine | Sessões, cache e filas | Redis protocol | EV-HEAD-008, 009 |
| S3 | Adobe S3Mock 4.7 no Compose; interface S3 | Armazenar anexos | S3/HTTP | EV-HEAD-006, 017 |

O Compose é uma configuração de execução disponível no repositório; não comprova sozinho a topologia de produção.

### Comunicação arquitetural

| Origem | Destino | Finalidade | Protocolo/tecnologia | Natureza |
|---|---|---|---|---|
| Cliente | Nginx | Requisição web/API | HTTP | Síncrona |
| Nginx | Aplicação | Execução PHP | FastCGI | Síncrona |
| Aplicação | PostgreSQL | Consultas e transações | PDO/PostgreSQL | Síncrona |
| Aplicação/worker | Redis | Cache, sessão e fila | Redis/Predis | Síncrona/assíncrona conforme uso |
| Aplicação | S3 | Upload e URL temporária | S3/Flysystem | Síncrona |
| Worker | WhatsApp Cloud | Envio de template | HTTPS/Graph API | Síncrona dentro do job |
| Worker | Twilio | Envio SMS | HTTPS/form + Basic Auth | Síncrona dentro do job |

### ADRs aplicáveis

A escolha de S3 para anexos e Redis para sessões está registrada na [ADR-008](adrs/ADR-008-s3-sessoes-redis.md), vigente e observável na configuração atual.

As ADRs [ADR-001](adrs/ADR-001-monolito-laravel-blade.md), [ADR-003](adrs/ADR-003-filas-lembretes.md), [ADR-004](adrs/ADR-004-canais-lembrete.md), [ADR-005](adrs/ADR-005-api-v1.md), [ADR-006](adrs/ADR-006-sanctum-api.md), [ADR-007](adrs/ADR-007-infraestrutura-distribuida.md), [ADR-009](adrs/ADR-009-criptografia-hash.md), [ADR-010](adrs/ADR-010-tenant-id-escopo-global.md), [ADR-011](adrs/ADR-011-whatsapp-fallback.md) e [ADR-012](adrs/ADR-012-servico-disponibilidade.md) têm mecanismos observáveis ou parcialmente observáveis no HEAD. [ADR-002](adrs/ADR-002-isolamento-schema-clinica.md) é histórica e substituída; não representa a arquitetura atual.

## 3. Componentes

Os componentes abaixo são agrupamentos lógicos para o nível HLD/C4; não significam que cada classe seja um componente independente.

| Componente | Responsabilidade | Dependências principais | Evidências |
|---|---|---|---|
| Entrada web/API | Rotas, controllers, validação e respostas | Middleware, models, serviços | EV-HEAD-012/013 |
| Autenticação e tenancy | Sessão, Sanctum, contexto e escopo tenant | User, Paciente, Tenant, Eloquent | EV-HEAD-010, 014/015 |
| Agenda e disponibilidade | Horários, conflitos, bloqueios e feriados | Agendamento, Bloqueio, Profissional, Serviço | EV-HEAD-021/027 |
| Persistência | Models, relações e migrations | PostgreSQL/Eloquent | EV-HEAD-007/011 |
| Lembretes | Scheduler, comando, job, fábrica e fallback | Redis, HTTP, configuração | EV-HEAD-009, 018–020 |
| Anexos | Upload, metadados e URLs temporárias | S3, Agendamento, Anexo | EV-HEAD-017 |
| Segurança de dados | Criptografia de campos e HMAC CPF | APP_KEY, configuração | EV-HEAD-016 |
| Eventos de domínio | Log de status e aviso de lista de espera | Event dispatcher, models | EV-HEAD-022 |
| Operação | Health, migrations, seed e relatórios CLI | Artisan, PostgreSQL | EV-HEAD-024 |
| Observabilidade | Logs e integração Sentry condicional | Monolog, Sentry | EV-HEAD-023 |

Dependências internas relevantes:

- rotas → controllers → models/serviços;
- controllers API → `Disponibilidade` → models de agenda;
- `BelongsToTenant` → `TenantContext` → `TenantScope`;
- scheduler → comando → job → `CanalLembrete` → WhatsApp/SMS;
- `Agendamento` → evento → listeners;
- controllers de anexos → `ArmazenamentoAnexos` → S3 + `Anexo`.

## 4. Fluxo de requisição

### Web autenticado

1. Browser envia HTTP ao Nginx.
2. Nginx encaminha PHP por FastCGI para a aplicação.
3. Grupo web inicia sessão, cookies, CSRF e bindings.
4. `auth` autentica `User`; `tenant` carrega o `Tenant` a partir do usuário e popula `TenantContext`.
5. Controller valida entrada, consulta models com escopo tenant e persiste no PostgreSQL.
6. A resposta retorna ao cliente; operações de anexo usam S3 e metadados relacionais.

### API de paciente

1. `POST /api/v1/auth/token` valida clínica, email e senha e emite token Sanctum.
2. Requisições protegidas passam por `auth:sanctum` e `tenant`.
3. `GET /horarios` delega cálculo para `Disponibilidade`.
4. `POST /agendamentos` valida dados, obtém serviço, abre transação, bloqueia o profissional, verifica conflito/horário e cria o agendamento.
5. `DELETE /agendamentos/{id}` altera o status para cancelado.

### Lembretes assíncronos

O scheduler executa `lembretes:enfileirar` a cada dez minutos. O comando seleciona agendamentos ativos nas próximas 24 horas, usa `Cache::add` para deduplicação e despacha o job na fila `notificacoes`. O worker executa o job, tenta os canais elegíveis, registra falhas e grava `lembrete_enviado_em` quando um canal conclui sem exceção.

### Alteração de status

`Agendamento::alterarStatus` salva o novo status e dispara `AgendamentoStatusAlterado`. Os listeners registram a alteração e, quando cancelado, marcam entradas elegíveis da lista de espera como avisadas. O código não demonstra envio efetivo desse aviso por provedor.

## 5. Modelo de dados

PostgreSQL é o armazenamento relacional central. As entidades relevantes são:

| Entidade | Relações/responsabilidade |
|---|---|
| Tenant | Clínica, usuários, timezone e escopo de dados |
| User | Usuário do painel, papel e tenant |
| Paciente | Paciente, credenciais API, CPF cifrado/hash e agendamentos |
| Profissional | Profissional e disponibilidades |
| Servico | Serviço e duração |
| Disponibilidade | Faixas de atendimento do profissional |
| Bloqueio | Bloqueios globais ou por profissional |
| Agendamento | Paciente, profissional, serviço, status, horário e anexos |
| Anexo | Metadados do arquivo S3 vinculado a agendamento |
| ListaEspera | Paciente, data desejada e profissional/serviço opcionais |
| Personal access token | Tokens Sanctum de pacientes |

O isolamento atual é lógico: tabelas no schema público carregam `tenant_id`, `BelongsToTenant` aplica `TenantScope` e o contexto é preenchido por middleware. O mecanismo histórico por schema da [ADR-002](adrs/ADR-002-isolamento-schema-clinica.md) não é apresentado como ativo.

## 6. Interfaces públicas

### Web

Inclui health check, login/logout, agenda, criação/alteração de agendamentos, anexos, pacientes, profissionais e lista de espera. As rotas de negócio estão protegidas por sessão e `tenant`; CSRF pertence ao grupo web.

### API REST

| Método | Caminho | Proteção | Finalidade |
|---|---|---|---|
| POST | `/api/v1/auth/token` | Pública para autenticação | Emitir token Sanctum de paciente |
| GET | `/api/v1/horarios` | Sanctum + tenant | Consultar horários livres |
| GET | `/api/v1/agendamentos` | Sanctum + tenant | Listar agendamentos do paciente |
| POST | `/api/v1/agendamentos` | Sanctum + tenant | Criar/reagendar agendamento |
| DELETE | `/api/v1/agendamentos/{id}` | Sanctum + tenant | Cancelar agendamento |

O consumidor externo/mobile é uma fronteira, não um componente implementado neste repositório.

### Integrações

WhatsApp Cloud usa Graph API com template e bearer token; Twilio usa endpoint de mensagens com autenticação básica; anexos usam S3/Flysystem e URL temporária. No `.env.example`, os drivers de mensagens são `log`; isso caracteriza a configuração de referência local, não a implantação real.

## 7. Escalabilidade

Mecanismos observáveis:

- worker separado do processo web para consumo de filas;
- scheduler separado para tarefas periódicas;
- Redis compartilhado para fila, cache e sessão;
- Nginx separado do PHP-FPM;
- S3 abstraído para anexos fora do filesystem local;
- paginação na listagem de agendamentos da API;
- lock transacional do profissional durante a criação de agendamento.

Esses mecanismos permitem separação de processos no Compose, mas não comprovam autoscaling, balanceamento produtivo, alta disponibilidade, pooling, limites de throughput ou crescimento horizontal efetivo. O Compose e o S3Mock devem ser tratados como configuração disponível de desenvolvimento/referência.

## 8. Segurança

### Autenticação e autorização

O painel usa guard web por sessão; pacientes usam tokens Sanctum. Rotas API protegidas exigem `auth:sanctum` e middleware de tenant. O modelo `User` possui papéis, mas não foram encontrados policies, Gates ou middleware aplicando autorização por papel às rotas observadas; essa é uma limitação/risk do HEAD.

### Isolamento

`IdentificarTenant` obtém o tenant do usuário autenticado. `TenantContext` mantém o tenant corrente; `BelongsToTenant` adiciona escopo global e preenche `tenant_id` na criação. Controllers também usam filtros por tenant em validações e consultas relevantes. Testes de tenancy verificam isolamento entre clínicas.

### Proteção de dados

CPF e notas clínicas usam casts `encrypted`; CPF possui `cpf_hash` derivado por HMAC-SHA-256 para busca; senhas usam cast `hashed`; cookies/CSRF são tratados pelo grupo web; URLs S3 são temporárias. O `.env.example` contém valores de desenvolvimento e não deve ser interpretado como segredo produtivo.

## 9. Observabilidade

O sistema registra eventos de negócio, falhas de fallback e mensagens de operação via Monolog. Há endpoint `/health`, health checks do Compose e marcador `/tmp/horalis-pronto` criado após banco, migrations e seed. Sentry está integrado ao handler/configuração, mas o DSN é opcional e o repositório não prova envio efetivo.

Não foram encontradas métricas, dashboards ou tracing efetivamente configurados. Portanto, não são declaradas garantias de monitoramento, SLO ou diagnóstico em produção.

## 10. Riscos

| Risco | Evidência | Condição de ocorrência | Impacto potencial |
|---|---|---|---|
| Autorização por papel incompleta | `User::$papel`, ausência de policies/middleware | Usuário autenticado acessar operações sem restrição de papel | Escopo funcional mais amplo que o esperado |
| Topologia de produção desconhecida | Compose local e S3Mock | Implantação divergir da configuração versionada | HLD não representar runtime real |
| Mensagens não entregues | Drivers `log` no `.env.example` | Credenciais/drivers externos não configurados | Lembrete apenas registrado em log |
| Tokens sem política efetiva demonstrada | `expiration=null`; `expires_at` apenas migrado | Token permanecer válido além do esperado | Superfície de acesso prolongada |
| Execução operacional no entrypoint | `migrate --force` e `db:seed --force` | Cada inicialização de FPM executar operações de banco | Efeitos operacionais não confirmados |
| Dependência de estado compartilhado | PostgreSQL/Redis sem HA comprovado | Indisponibilidade desses serviços | Sessão, fila e persistência indisponíveis |
| Observabilidade limitada | Sentry condicional e ausência de métricas | Falha sem logs suficientes | Diagnóstico operacional reduzido |

Esses itens são riscos arquiteturais identificados no as-is, não recomendações ou novas decisões.

### Rastreabilidade

As afirmações deste documento usam as evidências `EV-HEAD-001..030`, detalhadas na [matriz de evidências do HEAD](adrs/evidencias/matriz-de-evidencias-do-head.md) e no [relatório de engenharia reversa](adrs/investigacao/analise-da-arquitetura-no-head.md). As ADRs históricas aplicáveis estão no [índice oficial](adrs/README.md). A matriz específica do HLD está em [matriz de rastreabilidade do HLD](adrs/evidencias/matriz-de-rastreabilidade-do-hld.md).

### Limitações arquiteturais

O HLD descreve código, configuração e testes versionados; não comprova produção, autoscaling, HA, uso efetivo de provedores, execução de migrations, consumidor mobile, métricas ou políticas operacionais externas. A validação definitiva do HLD contra código e ADRs pertence ao Passo 17.
