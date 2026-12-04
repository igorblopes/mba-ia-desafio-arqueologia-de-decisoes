# INV-COD-002 — Isolamento inicial por schema

| Campo | Registro |
|---|---|
| Candidato | DEC-CAND-002 |
| Grupo | GRP-GIT-002 |
| Janela | 2019-05-08 a 2019-05-10 |
| Estado anterior | `92b00f0` — não havia middleware/schema por clínica |
| Introdução | `7a4da6a` — `DefinirSchemaTenant`, `GerenciadorSchemas` e migrations tenant |
| Consolidação inicial | `797ec44` — comando `TenantsMigrate` |
| Estado de substituição | `827b1b7` — middleware/schema por clínica removidos |

## Comparação técnica

Em `7a4da6a`, o middleware obtém o tenant do usuário e chama `GerenciadorSchemas::usar`. O gerenciador altera `database.connections.pgsql.schema`, purga/reconecta o banco e usa `[$tenant->schema, 'public']` no `search_path`. As migrations clínicas são separadas em `database/migrations/tenant/`; `797ec44` adiciona migração por tenant.

Em `827b1b7`, são removidos `DefinirSchemaTenant`, `GerenciadorSchemas`, `TenantsMigrate` e `CriarTenant`; entra `IdentificarTenantPorCabecalho`, com `X-Clinica`, e os modelos passam a usar `tenant_id`/escopo global.

## Fluxo comprovado

Antes: usuário autenticado → middleware → `Tenant` → troca de `search_path` → consulta em schema da clínica.

Depois: requisição → middleware identifica `Tenant` por cabeçalho → `TenantContext` → modelos com `TenantScope` filtram `tenant_id`.

## Consequências e limitações

A trajetória comprova substituição técnica do mecanismo de isolamento. Não comprova, sozinha, que todos os dados de produção foram migrados nem a motivação da troca.

## Evidências

- EV-COD-003: `7a4da6a`, middleware, gerenciador e migrations tenant.
- EV-COD-004: `797ec44`, `TenantsMigrate.php`.
- EV-COD-005: `827b1b7`, remoções, novo middleware e migração de remoção de schema.
