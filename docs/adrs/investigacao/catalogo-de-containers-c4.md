# Catálogo de containers C4 — Passo 19

## Referência

- `BASE_COMMIT`: `683762ff17c93179b597bb06c703a80d82d82d06`.
- `HEAD_COMMIT` arquitetural: `89ba715711ffdee5c84a49b252d315845ce307cb`.
- HEAD da elaboração: `f0b28acc9cb2e390e84751b44db5ea33f590e890`.
- Fonte principal: `docker-compose.yml`, Dockerfile, Nginx, configurações Laravel, rotas e HLD validado.

## Inventário consolidado

| ID | Container | Alias | Tecnologia | Responsabilidade | Evidências |
|---|---|---|---|---|---|
| C2-001 | Proxy web | `nginx` | Nginx 1.27.5 Alpine | Receber HTTP, servir `public` e encaminhar PHP por FastCGI | EV-HEAD-004, 006 |
| C2-002 | Aplicação web/API | `app` | Laravel 10.50.3, PHP-FPM 8.2 | Painel, API v1, domínio, autenticação, tenancy, persistência e integrações | EV-HEAD-001, 002, 005, 012, 013 |
| C2-003 | Worker de filas | `worker` | PHP/Laravel `queue:work redis` | Consumir jobs de lembrete, retries, fallback e chamadas aos provedores | EV-HEAD-009, 018, 019, 020, 026 |
| C2-004 | Scheduler | `scheduler` | PHP/Laravel `schedule:work` | Disparar periodicamente `lembretes:enfileirar` | EV-HEAD-006, 018 |
| C2-005 | Banco relacional | `postgres` | PostgreSQL 16.15 | Persistir dados clínicos, tenancy, agenda, anexos e tokens | EV-HEAD-007, 011 |
| C2-006 | Cache, sessão e filas | `redis` | Redis 7.2.16, Predis | Cache, sessões e transporte das filas | EV-HEAD-008, 009 |
| C2-007 | Armazenamento de anexos | `s3` | S3 compatível; S3Mock 4.7 no Compose | Persistir binários e fornecer URLs temporárias | EV-HEAD-006, 017 |

O Compose comprova a topologia de referência versionada, não a topologia produtiva. O S3 foi mantido como container/serviço arquitetural do inventário do HLD porque possui serviço configurado no Compose, mas permanece fora da fronteira da Horalis no C4 N2, em continuidade com o C4 N1 e o C4 N3. Sua gestão produtiva permanece desconhecida.

## Unidades investigadas e excluídas

| Elemento | Classificação | Justificativa | Evidências |
|---|---|---|---|
| Controllers, models, middleware e serviços | Componentes internos | Não são unidades executáveis independentes no HEAD | EV-HEAD-010, 012, 021 |
| Jobs individuais e comando `lembretes:enfileirar` | Código executado por worker/scheduler | Não constituem containers separados; pertencem ao processo Laravel correspondente | EV-HEAD-018, 026 |
| `php-fpm` | Runtime da aplicação | Está representado dentro de `app`, não como aplicação adicional | EV-HEAD-005 |
| `postgres-data` | Volume Docker | É volume de persistência, não um container arquitetural | `docker-compose.yml` |
| Aplicativo mobile | Sistema/cliente externo não implementado | O repositório expõe a API, mas não contém o cliente | EV-HEAD-029 |
| WhatsApp, Twilio e Sentry | Sistemas externos | Integrações fora da fronteira de containers da Horalis | EV-HEAD-020, 023 |
| Meilisearch, schema por clínica e outros mecanismos históricos | Obsoletos/descartados | Não estão ativos no HEAD atual | ADR-002, investigações históricas |

## Container principal para o Nível 3

O container `app` é o candidato principal para expansão no C4 Nível 3. Ele concentra a entrada web/API, autenticação/tenancy, agenda, persistência, lembretes, anexos, segurança de dados, eventos, operação e observabilidade lógica. Worker e scheduler compartilham código com `app`, mas não devem ser expandidos simultaneamente no primeiro diagrama de componentes.
