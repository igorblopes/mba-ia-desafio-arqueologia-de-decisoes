# INV-COD-009 — Transição de schemas para tenant_id

| Campo | Registro |
|---|---|
| Candidatos | DEC-CAND-009 e DEC-CAND-010 |
| Grupo | GRP-GIT-008 |
| Janela | 2022-06-07 a 2022-06-28 |
| Estado anterior | `f61f605` — escopo global e testes de isolamento já presentes |
| Estados intermediários | `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605` |
| Estado posterior | `827b1b7` — schema removido e cabeçalho/tenant_id consolidados |
| Estado BASE | `683762f` — `TenantScope`, `TenantContext`, `BelongsToTenant` e migrations public |

## Comparação técnica

`396964c` cria contexto, trait e escopo global; `e75b0d0` define tenant a partir do usuário; `08fab1a` adiciona `tenant_id` às tabelas; `f60eb60` copia registros de cada schema para `public`, remapeando chaves estrangeiras e avisando que tokens não são copiados; `f61f605` adiciona testes de isolamento. `827b1b7` remove o caminho de schema e troca o middleware por identificação via `X-Clinica`.

## Fluxo comprovado no BASE

Middleware/entrada define `TenantContext` → models com `BelongsToTenant` aplicam `TenantScope` → criações herdam `tenant_id` → consultas filtram o tenant. Testes cobrem paciente, agenda, CPF, anexo e herança na criação.

## Consequências e limitações

A migração técnica e os testes de isolamento são comprovados. A execução em produção, a completude dos dados e a validade do cabeçalho em todos os consumidores permanecem desconhecidas. O comando explicitamente informa que tokens precisam de novo login.

## Evidências

- EV-COD-024: `396964c`, contexto/escopo/trait.
- EV-COD-025: `08fab1a`, migrations com `tenant_id`.
- EV-COD-026: `f60eb60`, cópia e remapeamento.
- EV-COD-027: `f61f605`, testes de isolamento.
- EV-COD-028: `827b1b7`, remoção do schema e novo middleware.
