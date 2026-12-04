# Preparação dos diagramas C4 a partir do HEAD

## Nível 1 — Contexto

| Elemento | Tipo | Relação | Evidências |
|---|---|---|---|
| Horalis | Sistema em escopo | Oferece painel e API de agendamento | EV-HEAD-001, 012, 013 |
| Usuário de clínica | Ator | Acessa painel web autenticado | EV-HEAD-013, 015 |
| Paciente/consumidor externo | Ator/sistema externo | Usa token e API v1 | EV-HEAD-012, 014, 029 |
| WhatsApp Cloud | Sistema externo | Envia templates via Graph API | EV-HEAD-019, 020 |
| Twilio SMS | Sistema externo | Envia SMS via HTTP Basic Auth | EV-HEAD-019, 020 |
| S3 compatível | Sistema externo/infraestrutura | Armazena anexos e fornece URLs | EV-HEAD-017 |
| Sentry | Sistema externo opcional | Recebe erros quando DSN está configurado | EV-HEAD-023 |

## Nível 2 — Containers arquiteturais

| Container | Tecnologia | Relações |
|---|---|---|
| Aplicação web/API | Laravel 10, PHP-FPM 8.2 | Nginx, PostgreSQL, Redis, S3, externos |
| Worker | Processo `queue:work` no mesmo app image | Redis, aplicação/domínio, provedores |
| Scheduler | Processo `schedule:work` no mesmo app image | Aplicação e Redis |
| Nginx | Nginx Alpine | Browser/cliente → PHP-FPM |
| PostgreSQL | PostgreSQL 16 | Aplicação via PDO |
| Redis | Redis 7 | Sessões, cache e filas |
| S3 | Adobe S3Mock 4.7 no Compose; interface S3 | Aplicação via Flysystem |

## Nível 3 — Componentes do container Aplicação

Controllers/rotas, middleware de autenticação e tenancy, modelos Eloquent/migrations, `Disponibilidade`, componentes de lembrete, `ArmazenamentoAnexos`, `HashCpf`, eventos/listeners e comandos Artisan são os componentes candidatos. O agrupamento é lógico; classes individuais não são tratadas automaticamente como containers C4.

## Relações e limitações

Protocolos identificados: HTTP/JSON, HTTP Graph API, HTTP form-encoded Twilio, PDO PostgreSQL, Redis, Flysystem S3 e FastCGI Nginx→PHP-FPM. A topologia de produção, autoscaling, observabilidade efetiva e implementação do consumidor mobile permanecem desconhecidas.

## Resultado da auditoria do HLD — Passo 17

Os elementos de contexto, containers e componentes foram validados contra o HLD corrigido. Não houve omissão de container ou relação arquitetural; a produção dos diagramas oficiais permanece reservada ao Passo 18.
