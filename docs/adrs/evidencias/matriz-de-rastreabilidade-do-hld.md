# Matriz de rastreabilidade do HLD

Referência: `HEAD_COMMIT=89ba715711ffdee5c84a49b252d315845ce307cb`.

| HLD | Afirmação | Evidências | ADRs aplicáveis | Natureza |
|---|---|---|---|---|
| HLD-001 | Horalis é monólito Laravel/PHP com web e API no mesmo app | EV-HEAD-001/002/004/006 | ADR-001, ADR-005 | Confirmada |
| HLD-002 | Compose separa app, worker, scheduler, Nginx, Postgres, Redis e S3 | EV-HEAD-004/006/007/008/009 | ADR-007/008 | Confirmada no Compose; produção desconhecida |
| HLD-003 | Tenancy atual usa `tenant_id`, contexto e escopo global | EV-HEAD-010/011 | ADR-010; ADR-002 histórica | Confirmada |
| HLD-004 | API v1 usa Sanctum e middleware tenant | EV-HEAD-012/014 | ADR-005/006 | Confirmada |
| HLD-005 | Lembretes usam scheduler, Redis, worker e fallback de canais | EV-HEAD-009/018/019/026 | ADR-003/004/011 | Confirmada no código |
| HLD-006 | Anexos usam S3 e URLs temporárias | EV-HEAD-017 | ADR-008 | Confirmada no código/configuração |
| HLD-007 | CPF/notas são cifrados e CPF possui HMAC | EV-HEAD-016 | ADR-009 | Confirmada |
| HLD-008 | Disponibilidade valida faixas, conflitos, bloqueios e feriados | EV-HEAD-021/027 | ADR-012 | Confirmada |
| HLD-009 | Autorização por papel não está aplicada nas rotas observadas | EV-HEAD-015 | Nenhuma nova ADR | Limitação/risk observado |
| HLD-010 | Logs, health e Sentry condicional sustentam observabilidade | EV-HEAD-023/024 | ADR-007 | Confirmada/condicional |
| HLD-011 | Escalabilidade horizontal e HA não são comprovadas | EV-HEAD-028 | ADR-007/008 | Limitação |
| HLD-012 | Drivers de mensagem no exemplo são `log` | EV-HEAD-030 | ADR-011 | Configuração local; produção desconhecida |

O HLD não transforma relações históricas em mecanismos atuais sem evidência no HEAD.

## Resultado da auditoria — Passo 17

As 12 afirmações passaram na reauditoria contra o código e as ADRs. A única correção foi o link documental da ADR-007 no HLD; nenhuma afirmação arquitetural ou evidência foi alterada.
