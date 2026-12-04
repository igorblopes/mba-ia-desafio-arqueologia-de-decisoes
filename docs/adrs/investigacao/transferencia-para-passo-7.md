# Transferência para o Passo 7 — Engenharia reversa

## Referência

- BASE_COMMIT: 683762ff17c93179b597bb06c703a80d82d82d06
- Commits inventariados/analisados: 163/163
- Merges: 0
- Root: c5c258bd3a316b8e48b29a39dea2534a5dbe3a39
- Relatório: analise-do-historico-git.md
- Inventário: inventario-de-commits.md

## Prioridades

1. Schema por clínica versus tenant_id global.
2. Criptografia, cpf_hash e conversão.
3. Filas, locks, worker e canais.
4. API v1, Sanctum e tenant.
5. S3, URLs temporárias e sessões Redis.
6. Reverts do Scout/Meilisearch.
7. WhatsApp, opt-in e fallback.
8. Disponibilidade extraída para serviço.
9. Entrypoint e containers atuais.

## Commits e caminhos prioritários

- 7a4da6a: app/Http/Kernel.php e database/migrations/tenant/.
- 797ec44: app/Console/Commands/TenantsMigrate.php.
- e4cf1d5: docker-compose.yml e worker.
- d79772d: app/Console/Commands/EnfileirarLembretes.php.
- 850b301: app/Lembretes/CanalLembrete.php.
- 4381c6b/e75f608: Sanctum e AuthController API.
- 72295a3/1eec607/4e96d46: S3, anexos e sessões.
- 1be1d22/1896d92: criptografia e comando de conversão.
- 396964c/08fab1a/827b1b7: escopo tenant, migrations e remoção de schema.
- a08461f/8629f57/a9de541/307e564/c99efbb: experimento e reversões Meilisearch.
- 174d1ba/e1dc55f/16d93d2: WhatsApp e fallback.
- e3b2252/8cd4f7d: serviço de disponibilidade.
- eff7ee9: docker/entrypoint.sh e docker/aguardar-banco.php.

## Perguntas

- Qual era o comportamento exato antes e depois de cada grupo?
- Quais componentes e dependências foram realmente afetados?
- A migração de tenancy foi completa?
- O que permanece no HEAD?
- Quais testes demonstram consequências?
- Quais commits são implementação, correção ou apenas operação?
- Quais caminhos e hashes fundamentarão ADRs?

## Limitações

A classificação é preliminar; mensagens não comprovam motivação; a engenharia reversa deve consultar estados históricos sem modificar a árvore de trabalho.

## Critério de conclusão

Cada grupo prioritário deve possuir estado anterior/posterior, arquivos, dependências, comportamento demonstrável, testes relacionados, limitações e vínculo com evidências documentais.
