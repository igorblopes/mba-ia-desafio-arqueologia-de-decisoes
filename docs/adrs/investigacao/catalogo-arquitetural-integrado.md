# Catálogo arquitetural integrado — Passo 21

Referência comum: `BASE_COMMIT=683762ff17c93179b597bb06c703a80d82d82d06`; `HEAD_COMMIT=89ba715711ffdee5c84a49b252d315845ce307cb`; HEAD da auditoria `bbca0d261f5c06b3534f35b15cdc84b934f693e0`.

| ID | Nome arquitetural | Alias | Categoria | Proprietário | Tecnologia | Responsabilidade | Evidências |
|---|---|---|---|---|---|---|---|
| SYS-001 | Horalis | `horalis` | Sistema | — | Laravel/PHP | Agendamento clínico, painel, API, lembretes, anexos e tenancy | EV-HEAD-001, 012, 013 |
| ATOR-001 | Usuário da clínica | `ator_clinica` | Pessoa | Externo | Browser | Opera painel web | EV-HEAD-013 |
| ATOR-002 | Paciente | `ator_paciente` | Pessoa | Externo | Cliente API | Consulta e gerencia agendamentos | EV-HEAD-012, 014 |
| SYS-EXT-001 | Consumidor externo da API | `consumidor_api` | Sistema externo | Externo | HTTPS/JSON | Consome API v1 | EV-HEAD-029 |
| SYS-EXT-002 | WhatsApp Cloud | `whatsapp` | Sistema externo | Externo | Graph API | Entrega templates de lembrete | EV-HEAD-020 |
| SYS-EXT-003 | Twilio SMS | `twilio` | Sistema externo | Externo | HTTPS/form + Basic Auth | Entrega SMS de lembrete | EV-HEAD-020 |
| SYS-EXT-004 | Sentry | `sentry` | Sistema externo opcional | Externo | Sentry SDK/HTTPS | Recebe erros/tracing quando configurado | EV-HEAD-023 |
| CONT-001 | Proxy web | `nginx` | Container | Horalis runtime | Nginx 1.27.5 Alpine | Entrada HTTP e FastCGI | EV-HEAD-004, 006 |
| CONT-002 | Aplicação web/API | `app` | Container principal | Horalis | Laravel 10.50.3/PHP-FPM 8.2 | Interfaces, domínio e coordenação | EV-HEAD-001, 002, 005, 012, 013 |
| CONT-003 | Worker de filas | `worker` | Container | Horalis runtime | Laravel queue:work | Executa jobs de lembrete | EV-HEAD-009, 018 |
| CONT-004 | Scheduler | `scheduler` | Container | Horalis runtime | Laravel schedule:work | Dispara enfileiramento periódico | EV-HEAD-006, 018 |
| CONT-005 | Banco relacional | `postgres` | Armazenamento | Dependência runtime | PostgreSQL 16.15 | Persistência clínica | EV-HEAD-007, 011 |
| CONT-006 | Cache, sessão e filas | `redis` | Armazenamento | Dependência runtime | Redis 7.2.16/Predis | Estado transitório e transporte de jobs | EV-HEAD-008, 009 |
| CONT-007 | Armazenamento de anexos | `s3` | Armazenamento externo | Dependência runtime | S3 compatível/S3Mock 4.7 | Arquivos e URLs temporárias | EV-HEAD-006, 017 |
| COMP-001..010 | Componentes da aplicação | `entrada`…`observabilidade` | Componentes | `app` | PHP/Laravel | Capacidades internas detalhadas no catálogo de componentes | EV-HEAD-010..023 |

## Interfaces e mecanismos

HTTP/JSON e FastCGI entram por Nginx; Eloquent/PDO acessa PostgreSQL; Redis/Predis atende cache, sessão e filas; Flysystem usa S3; canais usam Graph API e Twilio; Handler/logging integra Sentry condicionalmente. O catálogo preserva a diferença entre serviço no Compose e topologia produtiva desconhecida.

## Consolidação de processo — Passo 22

Este catálogo descreve arquitetura derivada de fontes primárias e matrizes de evidências. Sessões, prompts e erros da IA são rastreados separadamente; não são elementos arquiteturais nem evidências independentes da implementação.
