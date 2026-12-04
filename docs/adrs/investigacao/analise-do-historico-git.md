# Análise do histórico Git

## 1. Objetivo e escopo

Esta etapa investigou a ancestralidade original até o BASE_COMMIT, inventariou todos os commits, analisou topologia, distribuição temporal, grupos de mudanças e evidências Git, e preparou perguntas para engenharia reversa.

Não foram usados commits da execução do desafio como evolução arquitetural da Horalis. Não foram produzidas ADRs definitivas, status finais ou HLD/C4.

## 2. Referência e integridade

- BASE_COMMIT: 683762ff17c93179b597bb06c703a80d82d82d06.
- Clone raso: false.
- BASE_COMMIT existe como objeto commit.
- BASE_COMMIT é ancestral da main.
- História investigada: 163 commits.
- Root: c5c258bd3a316b8e48b29a39dea2534a5dbe3a39.
- Merges na ancestralidade: 0.
- Primeiro commit: 2019-04-01.
- Último commit do BASE_COMMIT: 2026-11-26.
- git fsck --full: sem inconsistências.
- Cobertura do inventário: 163 de 163, 100%.

O brief descreve o produto até novembro de 2025 com seis pessoas. O histórico efetivo inclui ainda dois commits documentais posteriores, em 2026: exportação do contexto e inclusão do enunciado. Eles foram inventariados, mas separados da evolução do produto.

## 3. Topologia e cronologia

O histórico investigado é linear: um root e nenhum merge. Portanto não houve necessidade de resolver pais de merge ou dupla contabilização por integração de branches. Ainda assim, autoria, data de autoria, data de commit, ordem ancestral e datas dos rastros permanecem dimensões distintas.

O inventário completo está em [inventario-de-commits.md](inventario-de-commits.md). Cada linha possui hash completo, datas, autor, mensagem, categoria preliminar e situação.

## 4. Distribuição temporal

| Ano | Commits |
|---|---:|
| 2019 | 40 |
| 2020 | 24 |
| 2021 | 25 |
| 2022 | 25 |
| 2023 | 22 |
| 2024 | 13 |
| 2025 | 12 |
| 2026 | 2 |

Os períodos de maior atividade foram 2019, a construção do MVP; 2021, API e infraestrutura distribuída; e 2022, segurança e mudança de tenancy. Ausência relativa de commits não prova ausência de discussões ou decisões.

## 5. Classificação preliminar dos commits

Classificação heurística e revisável, baseada em mensagens e inspeção dirigida:

| Categoria | Quantidade |
|---|---:|
| Manutenção/funcionalidade | 55 |
| Evolução potencialmente arquitetural | 38 |
| Correção/ajuste | 23 |
| Infraestrutura | 18 |
| Testes | 12 |
| Dependências/framework | 7 |
| Documentação | 4 |
| Refatoração | 3 |
| Reversão | 3 |
| Total | 163 |

A categoria é instrumento de triagem, não prova de ADR. A análise de um diff pode reclassificar um commit.

## 6. Principais grupos de commits

| Grupo | Janela | Commits representativos | Mudança observada | Candidata |
|---|---|---|---|---|
| GRP-GIT-001 | 2019-04 | c5c258b, 92b00f0 | Laravel 5.8 e remoção do frontend para Blade | DEC-CAND-001 |
| GRP-GIT-002 | 2019-05 | 7a4da6a, 797ec44, a9fcba1 | Schema/migrations/search_path e criação de tenant | DEC-CAND-002 |
| GRP-GIT-003 | 2020-02 | e4cf1d5, 2fb26b9, d79772d, 6252025, 8142e75 | Redis, worker, job, enfileiramento, failed jobs e lock | DEC-CAND-003 |
| GRP-GIT-004 | 2020-03 | 850b301, 8aad430, ecca671 | Interface de canal, Twilio e configuração | DEC-CAND-004 |
| GRP-GIT-005 | 2021-03 | 4381c6b, e75f608, c1f87bc, 5d1b376, 4f09b9c | Sanctum, login e endpoints da API v1 | DEC-CAND-005/006 |
| GRP-GIT-006 | 2021-05/06 | 69b2887, d93c79b, 3f8c39d | Load balancer, scheduler e health check | DEC-CAND-007/015 |
| GRP-GIT-007 | 2021-08 | 72295a3, 1eec607, 220dd2e, 4e96d46 | S3, URLs temporárias, migração e sessões Redis | DEC-CAND-008 |
| GRP-GIT-008 | 2022-05/06 | 1be1d22, 98ff77d, 1896d92, 0b019de, 396964c, e75b0d0, 08fab1a, f60eb60, f61f605, 827b1b7 | Criptografia, hash, escopo, tenant_id, cópia e remoção de schema | DEC-CAND-009/010 |
| GRP-GIT-009 | 2023-05/06 | a08461f, 0494bd3, 8629f57, a9de541, 307e564, c99efbb | Scout/Meilisearch, indexação e três reverts | DEC-CAND-011 |
| GRP-GIT-010 | 2023-09 | 174d1ba, e1dc55f, 16d93d2, 0e38e8f | WhatsApp, opt-in, fallback e testes | DEC-CAND-012 |
| GRP-GIT-011 | 2025-01/02 | e3b2252, a09664a, 8cd4f7d | Serviço de disponibilidade e adoção pela API | DEC-CAND-016 |
| GRP-GIT-012 | 2025-03 | eff7ee9 | Entrypoint aguarda banco e roda migrations | DEC-CAND-014 |

Agrupamento é preliminar: proximidade não prova que commits representam uma única decisão.

## 7. Tecnologias e mudanças observadas

- Laravel 5.8 e Blade: c5c258b/92b00f0.
- Tenancy por schema, middleware e migrations: 7a4da6a/797ec44.
- Redis/worker e fila: e4cf1d5/d79772d.
- Canais de lembrete e Twilio: 850b301/8aad430.
- Sanctum/API: 4381c6b/e75f608.
- Load balancer/scheduler/health check: 69b2887/d93c79b/3f8c39d.
- S3/anexos/sessões Redis: 72295a3/1eec607/4e96d46.
- Criptografia/hash: 1be1d22/98ff77d/1896d92.
- Tenant global e remoção do schema: 396964c/08fab1a/827b1b7.
- Scout/Meilisearch: a08461f/8629f57; removido por reverts a9de541/307e564/c99efbb.
- WhatsApp/fallback: 174d1ba/e1dc55f/16d93d2.
- Serviço de disponibilidade: e3b2252/8cd4f7d.
- Entrypoint: eff7ee9.

Manifesto ou configuração demonstram declaração/alteração; utilização efetiva deve ser confirmada no Passo 7.

## 8. Janelas temporais preliminares

| Candidata | Primeiro indício Git | Último indício do grupo | Janela preliminar |
|---|---|---|---|
| 001 | 2019-04-01 | 2019-04-01 | 2019-04-01 |
| 002 | 2019-05-06 | 2019-05-17 | 2019-05-06 a 2019-05-17 |
| 003 | 2020-02-12 | 2020-02-27 | 2020-02-12 a 2020-02-27 |
| 004 | 2020-03-10 | 2020-03-16 | 2020-03-10 a 2020-03-16 |
| 005/006 | 2021-03-02 | 2021-03-23 | 2021-03-02 a 2021-03-23 |
| 008 | 2021-08-10 | 2021-08-17 | 2021-08-10 a 2021-08-17 |
| 009/010 | 2022-05-10 | 2022-06-28 | 2022-05-10 a 2022-06-28 |
| 011 | 2023-05-16 | 2023-06-06 | 2023-05-16 a 2023-06-06 |
| 012 | 2023-09-05 | 2023-09-19 | 2023-09-05 a 2023-09-19 |
| 016 | 2025-01-21 | 2025-02-18 | 2025-01-21 a 2025-02-18 |

São janelas de commits relacionados, não datas definitivas de decisão. Motivos, alternativas e aceitação ainda dependem do cruzamento.

## 9. Pistas documentais confirmadas ou ampliadas

O Git confirma que várias pistas documentais possuem mudanças correspondentes: schema, fila, canais, API, S3/Redis, criptografia/tenant, Meilisearch, WhatsApp e entrypoint. Isso corrobora existência de implementação ou alteração correspondente, mas não resolve sozinho motivação, escopo ou vigência.

O Git também revelou ou reforçou candidatas que exigem avaliação: scheduler/health check/load balancer e extração do serviço de disponibilidade.

## 10. Candidatos e possíveis descartes

As 14 candidatas documentais foram complementadas por DEC-CAND-015 e DEC-CAND-016. Nenhuma foi aprovada ou descartada definitivamente.

DEC-CAND-011 possui forte indício de descarte pelos 3 Es: experimento curto, reversão explícita e manutenção considerada desproporcional. Ainda assim, a classificação final fica para a etapa de análise arquitetural.

Correções, upgrades, formatação, testes e ajustes operacionais não foram automaticamente convertidos em candidatas.

## 11. Evidências e rastreabilidade

O catálogo contém evidências Git EV-GIT-001 a EV-GIT-021, além das documentais. Todas as evidências Git registram hash completo ou abreviado no grupo, caminho observado e relação com candidata; os hashes completos foram validados como commits na ancestralidade original.

A matriz de rastreabilidade foi ampliada com AF-016 a AF-024. As afirmações sobre diffs continuam preliminares até engenharia reversa dos estados anterior/posterior.

## 12. Plano de engenharia reversa

Prioridades para o Passo 7:

1. Comparar schema por clínica e tenant_id no modelo, middleware, migrations e comandos.
2. Confirmar criptografia, hash e conversão dos dados.
3. Inspecionar fila, lock, worker e canais.
4. Confirmar API v1, Sanctum e identificação de tenant.
5. Confirmar S3, URLs temporárias e sessões Redis.
6. Inspecionar reverts do Meilisearch e ausência no HEAD.
7. Inspecionar WhatsApp, fallback e opt-in.
8. Avaliar extração de disponibilidade e impacto estrutural.
9. Confirmar entrypoint e containers atuais.
10. Registrar estados anterior/posterior, arquivos, dependências e testes.

## 13. Auditoria

- 163/163 commits inventariados.
- Nenhum merge omitido: count de merges 0.
- Root considerado.
- Mensagens genéricas não foram excluídas do inventário.
- Commits documentais de 2026 foram separados do produto.
- Hashes e caminhos das evidências Git verificáveis.
- Não houve erro real da IA identificado nesta etapa.
- A classificação automática é preliminar e deverá ser revisada no Passo 7.

## 14. Limitações e pendências

- Mensagem de commit não prova motivação.
- Estatística temporal não prova fases arquiteturais.
- Manifesto/configuração não prova uso concreto.
- Reversão não prova que uma decisão nunca foi aceita.
- O Git não resolve sozinho divergências documentais.
- A investigação de código detalhada ainda não foi executada.
- Relações, status e 3 Es continuam preliminares.
- A lista interna do avaliador continua indisponível.

## 15. Checklist

- [x] BASE_COMMIT validado.
- [x] Histórico completo e não raso.
- [x] 163 commits inventariados.
- [x] Root, merges, autores e período identificados.
- [x] Distribuição temporal documentada.
- [x] Primeira passagem independente realizada.
- [x] Commits relevantes agrupados.
- [x] Tecnologias, dependências, introduções e reversões registradas.
- [x] Janelas preliminares identificadas.
- [x] Evidências Git catalogadas.
- [x] Timeline documental e Git integradas.
- [x] Candidatas complementadas.
- [x] Plano de engenharia reversa preparado.
- [x] Auditoria de cobertura realizada.
- [x] Transferência para Passo 7 preparada.
- [x] Nenhuma ADR definitiva produzida.
- [x] Nenhuma alteração fora de docs/adrs/ realizada.

**Status:** CONCLUÍDO.
