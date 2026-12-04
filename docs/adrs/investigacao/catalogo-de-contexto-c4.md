# Catálogo de contexto C4 — Horalis

Referência arquitetural: `HEAD_COMMIT=89ba715711ffdee5c84a49b252d315845ce307cb`.

## Elementos

| Elemento ID | Alias PlantUML | Nome exibido | Categoria C4 | Responsabilidade | Evidências |
|---|---|---|---|---|---|
| SYS-001 | `horalis` | Horalis | Sistema de software | Agendamento para clínicas, painel, API, disponibilidade, lembretes, anexos e tenancy | EV-HEAD-001, 012, 013, 029; HLD |
| ATOR-001 | `ator_clinica` | Usuário da clínica | Pessoa | Opera o painel web | EV-HEAD-013, rotas web, User |
| ATOR-002 | `ator_paciente` | Paciente | Pessoa | Autentica e gerencia agendamentos via interface cliente/API | EV-HEAD-012, 014, 029 |
| SYS-EXT-001 | `consumidor_api` | Aplicativo ou consumidor externo da API | Sistema externo | Consome a API REST v1; implementação não está no repositório | EV-HEAD-012, 029; HLD |
| SYS-EXT-002 | `whatsapp` | WhatsApp Cloud | Sistema externo | Recebe solicitação de mensagem template | EV-HEAD-019, 020, 030 |
| SYS-EXT-003 | `twilio` | Twilio SMS | Sistema externo | Recebe solicitação de SMS | EV-HEAD-019, 020, 030 |
| SYS-EXT-004 | `s3` | Armazenamento S3 compatível | Sistema externo/configurável | Armazena anexos e fornece URLs temporárias | EV-HEAD-006, 017 |
| SYS-EXT-005 | `sentry` | Sentry | Sistema externo opcional | Recebe erros/tracing se DSN configurado | EV-HEAD-023 |

## Relações

| Relação | Origem | Destino | Interação | Interface/mecanismo | Evidências |
|---|---|---|---|---|---|
| CTX-001 | ATOR-001 | SYS-001 | Opera painel web | HTTP, sessão web | EV-HEAD-013 |
| CTX-002 | ATOR-002 | SYS-001 | Consulta horários e gerencia agendamentos | HTTPS/JSON via API v1 | EV-HEAD-012, 014 |
| CTX-003 | SYS-EXT-001 | SYS-001 | Consome autenticação e recursos de agendamento | HTTPS/JSON API v1 | EV-HEAD-012, 029 |
| CTX-004 | SYS-001 | SYS-EXT-002 | Solicita lembretes template | HTTPS Graph API | EV-HEAD-019, 020 |
| CTX-005 | SYS-001 | SYS-EXT-003 | Solicita lembretes SMS | HTTPS API Twilio | EV-HEAD-019, 020 |
| CTX-006 | SYS-001 | SYS-EXT-004 | Armazena anexos e solicita URLs temporárias | S3/Flysystem HTTP | EV-HEAD-017 |
| CTX-007 | SYS-001 | SYS-EXT-005 | Envia erros/tracing quando configurado | Sentry SDK/HTTPS | EV-HEAD-023 |

## Limitações

O aplicativo mobile/cliente externo é representado apenas como consumidor externo da API; nenhuma tecnologia ou implementação interna foi inferida. O S3 é representado como serviço externo/configurável porque a aplicação usa a interface S3; o Compose local usa S3Mock. Sentry é opcional e não é afirmado como ativo em produção.
