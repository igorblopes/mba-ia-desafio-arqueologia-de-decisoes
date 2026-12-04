# INV-COD-010 — Experimento Scout/Meilisearch e reversão

| Campo | Registro |
|---|---|
| Candidato | DEC-CAND-011 |
| Grupo | GRP-GIT-009 |
| Janela | 2023-05-16 a 2023-06-06 |
| Estados | introdução `a08461f`/`0494bd3`/`8629f57`; reverts `a9de541`/`307e564`/`c99efbb` |
| Estado BASE | `683762f` — `Paciente` não usa `Searchable`; sem serviço Meilisearch no Compose |

## Comparação técnica

O experimento adiciona `laravel/scout`, configuração, serviço Meilisearch e `Searchable` no model; o controller usa busca Scout com filtro de `tenant_id`. Em 06/06, três commits `Revert` removem sucessivamente indexação, serviço e integração do model.

## Consequência demonstrável

O estado final da história original não contém esse mecanismo. A reversão é evidência forte de que a tentativa não foi consolidada; a mensagem documental fornece a motivação de manutenção/ganho, mas o código não mede o ganho.

## Evidências

- EV-COD-029: `a08461f`, dependência/configuração/model.
- EV-COD-030: `8629f57`, consumidor no controller.
- EV-COD-031: `a9de541`, `307e564`, `c99efbb`, três reverts.
