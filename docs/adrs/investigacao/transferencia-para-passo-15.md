# Transferência para o Passo 15

## Contexto validado

- Índice oficial: `../README.md`.
- HEAD da transferência: será o commit produzido ao final do Passo 14.
- BASE_COMMIT: `683762ff17c93179b597bb06c703a80d82d82d06`.
- 12 ADRs catalogadas, 11 `Accepted` e 1 `Superseded`.
- 12 nós e 9 relações normalizadas no grafo oficial.
- 4 candidatos descartados pelos 3 Es: DEC-CAND-007, 011, 013 e 014.
- Mermaid validado localmente; renderização remota no GitHub permanece pendente.

## Relação para investigação no HEAD

| ADR | Status | Mecanismo arquitetural | Indício de vigência | Evidências | Verificação necessária no HEAD |
|---|---|---|---|---|---|
| ADR-001 | Accepted | Monólito Laravel/Blade | Views e estrutura históricas | EV-ATA-001, EV-GIT-001, EV-COD-001/002 | Confirmar organização atual e consumidores |
| ADR-002 | Superseded | Schema por clínica | Histórico, não decisão sucessora | EV-ATA-002, EV-GIT-002/003/015 | Confirmar ausência/legado do middleware e migrations |
| ADR-003 | Accepted | Redis, jobs e worker | Código/configuração observáveis | EV-SLACK-003/004, EV-GIT-004..006 | Confirmar worker, fila e deduplicação atuais |
| ADR-004 | Accepted | Abstração de canais | Canais e fábrica históricas | EV-SLACK-005/006, EV-GIT-007 | Confirmar implementações e configuração |
| ADR-005 | Accepted | API REST `/api/v1` | Rotas/controllers históricos | EV-SLACK-007, EV-GIT-008 | Confirmar rotas e consumidores atuais |
| ADR-006 | Accepted | Sanctum | Middleware e tokens históricos | EV-SLACK-008, EV-GIT-008/009 | Confirmar autenticação atual e revogação |
| ADR-007 | Accepted | Scheduler, proxy, health check | Compose/código históricos | EV-GIT-010, EV-COD-014..016 | Confirmar deploy e topologia atual |
| ADR-008 | Accepted | S3 e Redis para sessões | Configuração/consumidores históricos | EV-SLACK-010/011, EV-GIT-011/012 | Confirmar drivers, bucket e migração |
| ADR-009 | Accepted | Criptografia e hash CPF | Model/comando históricos | EV-EMAIL-001/002, EV-GIT-013 | Confirmar casts, chave e dados atuais |
| ADR-010 | Accepted | `tenant_id` e escopo global | Models, migrations e testes históricos | EV-ATA-003/004, EV-PM, EV-COD-024..028 | Confirmar cobertura de models e isolamento atual |
| ADR-011 | Accepted | WhatsApp e fallback SMS | Configuração/canais históricos | EV-SLACK-015/016, EV-GIT-018/019 | Confirmar provedor, opt-in, retry e entrega |
| ADR-012 | Accepted | Serviço de disponibilidade | Serviço/API históricos | EV-GIT-020, EV-COD-035/036 | Confirmar consumidores, testes e comportamento atual |

## Focos de investigação

Investigar diretamente no HEAD: vigência real dos mecanismos, configurações de produção, integrações externas, filas/workers, drivers S3/Redis, autenticação, cobertura de tenancy, consumidores da API, canais de lembrete e serviço de disponibilidade. Não presumir vigência atual apenas pelo status `Accepted`.

## Limitações preservadas

Continuam válidos os Needs Input e divergências das ADRs. Não produzir HLD ou diagramas C4 nesta transferência.
