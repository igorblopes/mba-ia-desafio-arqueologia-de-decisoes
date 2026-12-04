# Plano de engenharia reversa — Passo 7

O plano foi organizado por grupo de mudança, candidato e dependências técnicas. A classificação abaixo trata implementação como fato de código e mantém motivação histórica como pergunta para o cruzamento das fontes.

| Investigação ID | Candidato ID | Mudança investigada | Commits | Componentes | Pergunta técnica | Prioridade | Situação |
|---|---|---|---|---|---|---|---|
| INV-COD-001 | DEC-CAND-001 | Remoção do frontend do skeleton | 92b00f0 | views, assets, build | O que foi efetivamente removido? | Média | Realizada |
| INV-COD-002 | DEC-CAND-002/009 | Schema por clínica e transição para tenant_id | 7a4da6a..827b1b7 | middleware, DB, models, migrations | Como o isolamento mudou? | Crítica | Realizada |
| INV-COD-003 | DEC-CAND-003 | Fila Redis, worker e deduplicação | e4cf1d5..8142e75 | commands, jobs, cache, worker | Qual é o fluxo assíncrono comprovado? | Crítica | Realizada |
| INV-COD-004 | DEC-CAND-004 | Abstração de canais | 850b301..16d93d2 | interface, job, canais, provider | Onde ficam contrato e fallback? | Alta | Realizada |
| INV-COD-005 | DEC-CAND-005/006 | API v1 e Sanctum | 4381c6b..e75f608 | routes, auth, model, migration | Qual contrato local foi implementado? | Crítica | Realizada |
| INV-COD-006 | DEC-CAND-007/015 | Infraestrutura distribuída | 69b2887..3f8c39d | proxy, Compose, scheduler, health | O que o código prova sobre operação? | Alta | Realizada |
| INV-COD-007 | DEC-CAND-008 | S3 e sessões Redis | 72295a3..4e96d46 | storage, controller, command, config | Houve transição e como? | Alta | Realizada |
| INV-COD-008 | DEC-CAND-010 | Criptografia e hash de CPF | 1be1d22..1896d92 | models, crypto, command, migrations | Como preservar busca com CPF cifrado? | Crítica | Realizada |
| INV-COD-009 | DEC-CAND-009 | Unificação de schemas | 396964c..827b1b7 | tenancy, migrations, copy command, tests | A substituição foi implementada e testada? | Crítica | Realizada |
| INV-COD-010 | DEC-CAND-011 | Scout/Meilisearch e reversão | a08461f..c99efbb | model, controller, Compose, deps | O experimento permaneceu? | Alta | Realizada |
| INV-COD-011 | DEC-CAND-012 | WhatsApp, opt-in e fallback | 174d1ba..16d93d2 | HTTP client, model, channels, config | Qual fallback existe no código? | Alta | Realizada |
| INV-COD-012 | DEC-CAND-016 | Serviço de disponibilidade | e3b2252..8cd4f7d | domain service, controllers, tests | Houve transferência de responsabilidade? | Média | Realizada |
| INV-COD-013 | DEC-CAND-014 | Entrypoint e readiness | eff7ee9 | Docker, PHP bootstrap, Compose | É mecanismo operacional ou arquitetural? | Média | Realizada |

## Cobertura

Foram realizadas 13 investigações, cobrindo os 12 grupos Git prioritários e a decomposição de tenancy em duas fichas para separar o mecanismo inicial da substituição. O grupo de resiliência de SMS de 2024 foi tratado como aspecto de `INV-COD-003`/`INV-COD-011`; os commits específicos devem ser revisados no Passo 8 quanto à relevância como candidata independente.
