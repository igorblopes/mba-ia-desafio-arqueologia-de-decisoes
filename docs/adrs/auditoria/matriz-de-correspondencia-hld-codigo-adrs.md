# Matriz de correspondência HLD, código e ADRs

| ADR | Status | Situação no HEAD | Aplicável ao HLD | Referência encontrada | Resultado |
|---|---|---|---|---|---|
| ADR-001 | Accepted | Monólito Laravel/Blade observado | Sim | HLD §§1–2 | PASS |
| ADR-002 | Superseded | Schema por clínica não ativo; `tenant_id` observado | Não, apenas histórico | HLD §§5/8 | PASS |
| ADR-003 | Accepted | Redis, scheduler, job e worker observados | Sim | HLD §§2/4/7 | PASS |
| ADR-004 | Accepted | Interface/fábrica/fallback observados | Sim | HLD §§2–4 | PASS |
| ADR-005 | Accepted | API `/api/v1` observada | Sim | HLD §§2/4/6 | PASS |
| ADR-006 | Accepted | Sanctum e token API observados | Sim | HLD §§2/6/8 | PASS |
| ADR-007 | Accepted | Compose, health e processos observados | Sim, com limite de produção | HLD §§2/7/9 | PASS |
| ADR-008 | Accepted | S3/Redis configurados e usados | Sim, condicional | HLD §§2/5–7 | PASS |
| ADR-009 | Accepted | Criptografia/HMAC observados | Sim | HLD §§5/8 | PASS |
| ADR-010 | Accepted | `tenant_id`/scope observados | Sim | HLD §§5/8 | PASS |
| ADR-011 | Accepted | WhatsApp/fallback observados; driver local log | Sim, condicional | HLD §§2/6/10 | PASS |
| ADR-012 | Accepted | Serviço de disponibilidade observado | Sim | HLD §§3–5 | PASS |

ADRs indevidamente referenciadas: 0. ADRs vigentes aplicáveis omitidas: 0. Mecanismos históricos apresentados como atuais: 0.
