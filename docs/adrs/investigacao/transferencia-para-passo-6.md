# Transferência para o Passo 6 — Histórico Git

## Contexto

As fontes documentais foram inventariadas e analisadas. Elas são pistas e evidências sobre afirmações, não substituem Git/código.

- BASE_COMMIT: 683762ff17c93179b597bb06c703a80d82d82d06
- Relatório: analise-dos-rastros-documentais.md
- Evidências: ../evidencias/catalogo-de-evidencias.md
- Rastreabilidade: ../evidencias/matriz-de-rastreabilidade.md
- Candidatas: decisoes-candidatas.md
- Timeline: linha-do-tempo.md

## Resultado

- Fontes: 8 analisadas.
- Evidências documentais: 28.
- Afirmações: 15.
- Candidatas: 14.
- Divergências: 4.
- Lacunas: 9.
- Relações candidatas: 5.
- Erros reais da IA nesta etapa: 0.

## Perguntas prioritárias

1. Em quais commits foram implementados monólito/Blade, schema por clínica, fila, canais, API, Sanctum, AWS, S3/Redis, criptografia, tenant_id, WhatsApp e entrypoint?
2. O que foi proposto versus efetivamente implementado?
3. Quais tecnologias foram removidas e quando?
4. A migração de schema para tenant_id foi completa?
5. Quais hashes e caminhos poderão fundamentar cada candidata?
6. As datas Git coincidem com as datas documentais?
7. Quais relações de substituição, emenda ou dependência são sustentáveis?

## Termos de busca

tenants:migrate, tenant_id, BelongsToTenant, IdentificarTenant, DefinirSchemaTenant, encrypted, cpf_hash, Redis, queue, worker, CanalLembrete, Twilio, Sanctum, api/v1, S3, temporaryUrl, Meilisearch, Scout, WhatsApp, timeout, retry_after, entrypoint, migrate, seed.

## Restrições

Não usar reset, checkout destrutivo, rebase ou reescrita. Não transformar motivo plausível em fato. Registrar hashes completos e caminhos reais. Não redigir ADR definitiva nesta etapa seguinte.

## Critério de conclusão do Passo 6

Cada evento Git relevante deve ter hash, data, mensagem, caminhos e relação explícita com evidência documental ou ser registrado como descoberta independente. Divergências entre cronologias devem permanecer visíveis.
