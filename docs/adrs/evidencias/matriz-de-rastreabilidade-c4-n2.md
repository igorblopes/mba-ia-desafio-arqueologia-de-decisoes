# Matriz de rastreabilidade — C4 Nível 2

| ID | Elemento/relação C4 N2 | Evidências primárias | HLD/ADRs | Resultado |
|---|---|---|---|---|
| C4-2-001 | `nginx` | EV-HEAD-004, 006 | HLD §2; ADR-007 | Confirmado |
| C4-2-002 | `app` web/API | EV-HEAD-001, 002, 005, 012, 013 | HLD §2; ADR-001, 005, 006, 010 | Confirmado |
| C4-2-003 | `worker` | EV-HEAD-009, 018, 019, 020, 026 | HLD §2; ADR-003, 004, 011 | Confirmado |
| C4-2-004 | `scheduler` | EV-HEAD-006, 018 | HLD §2/§4; ADR-003 | Confirmado |
| C4-2-005 | `postgres` | EV-HEAD-007, 011 | HLD §2/§5; ADR-010 | Confirmado |
| C4-2-006 | `redis` | EV-HEAD-008, 009 | HLD §2/§7; ADR-003, 007 | Confirmado |
| C4-2-007 | `s3` | EV-HEAD-006, 017 | HLD §2/§6; ADR-008 | Confirmado no Compose; produção desconhecida |
| C4-2-008 | Atores → `nginx` | EV-HEAD-012, 013, 029 | HLD §6; C4 N1 CTX-001..003 | Confirmado |
| C4-2-009 | `nginx` → `app` | EV-HEAD-004, 005 | HLD §2/§4 | Confirmado |
| C4-2-010 | `app` → `postgres` | EV-HEAD-007, 011 | HLD §2/§5 | Confirmado |
| C4-2-011 | `app` → `redis` | EV-HEAD-008, 009 | HLD §2/§7; ADR-003, 007 | Confirmado |
| C4-2-012 | `app` → `s3` | EV-HEAD-017 | HLD §2/§6; ADR-008 | Confirmado |
| C4-2-013 | `scheduler` → `redis` | EV-HEAD-009, 018 | HLD §4; ADR-003 | Confirmado |
| C4-2-014 | `worker` → `redis` | EV-HEAD-009, 018 | HLD §2/§4; ADR-003 | Confirmado |
| C4-2-015 | `worker` → WhatsApp/Twilio | EV-HEAD-019, 020, 026, 030 | HLD §6; ADR-004, 011 | Código/configuração confirmados; entrega externa desconhecida |
| C4-2-016 | `app` → Sentry | EV-HEAD-023 | HLD §2/§9; ADR-007 | Condicional |

## Cobertura

Os sete containers do HLD foram representados. Os elementos do C4 N1 foram preservados: atores chegam ao sistema pela entrada web/API; WhatsApp e Twilio são detalhados pelo worker; S3 é detalhado pelo armazenamento; Sentry permanece ligado à aplicação. O consumidor externo continua fora da fronteira e o mobile não é inventado.
