# INV-COD-008 — Criptografia de campos e busca por hash

| Campo | Registro |
|---|---|
| Candidato | DEC-CAND-010 |
| Grupo | GRP-GIT-008 |
| Janela | 2022-05-10 a 2022-05-17 |
| Estado anterior | `parent(1be1d22)` — CPF sem cast criptografado |
| Estados posteriores | `1be1d22`, `98ff77d`, `1896d92` |
| Estado BASE | `683762f` — cast `encrypted`, `cpf_hash` atualizado no saving |

## Comparação técnica

`1be1d22` transforma CPF em texto e aplica cast `encrypted`; também criptografa notas clínicas no model/fluxo. `98ff77d` cria HMAC-SHA256 normalizado em `HashCpf`, coluna `cpf_hash` e busca por hash, mantendo o CPF cifrado. `1896d92` cria comando idempotente por tentativa de descriptografia para converter dados existentes.

## Consequências demonstráveis

Leitura do CPF depende do cast cifrado; busca não consulta o CPF cifrado, mas o hash. A conversão percorre tenants/schemas no estado antigo e atualiza CPF/hash e notas. O código não comprova execução em produção, cobertura de todos os registros ou gestão operacional da chave.

## Evidências

- EV-COD-021: `1be1d22`, cast e alteração de notas.
- EV-COD-022: `98ff77d`, HMAC, coluna e consulta.
- EV-COD-023: `1896d92`, comando de conversão.
