# Decisões Arquiteturais da Horalis

## Apresentação

Este índice reúne as Architecture Decision Records reconstruídas retrospectivamente para a Horalis. Elas foram elaboradas a partir dos rastros disponíveis — histórico Git, código em estados históricos, `contexto/`, `docs/ARQUITETURA.md` e postmortems — e não foram escritas pelos autores originais nas datas indicadas.

O conjunto representa decisões arquiteturais selecionadas e comprováveis entre 2019 e 2025; não afirma recuperar todas as decisões tomadas pela empresa. `Needs Input`, divergências e limites de evidência permanecem explícitos nas ADRs.

## Escopo e referência histórica

- Período investigado: 2019–2025.
- Repositório de referência: `https://github.com/igorblopes/mba-ia-desafio-arqueologia-de-decisoes`.
- `BASE_COMMIT`: `683762ff17c93179b597bb06c703a80d82d82d06`.
- As ADRs foram validadas estrutural, cronológica e referencialmente no Passo 13.
- O grafo abaixo representa relacionamentos registrados nos metadados das ADRs; proximidade temporal não é tratada como causalidade.

## Catálogo de ADRs

| ADR | Título | Data | Status | Relacionamentos | Documento |
|---|---|---|---|---|---|
| ADR-001 | Adotar monólito Laravel com apresentação Blade no MVP | 2019-04-02 | Accepted | relates to ADR-002 | [Consultar](./ADR-001-monolito-laravel-blade.md) |
| ADR-002 | Isolar dados por schema PostgreSQL de cada clínica | 2019-05-08 | Superseded | superseded by ADR-010; relates to ADR-001 | [Consultar](./ADR-002-isolamento-schema-clinica.md) |
| ADR-003 | Processar lembretes por fila Redis e worker dedicado | 2020-02-12 | Accepted | relates to ADR-004 | [Consultar](./ADR-003-filas-lembretes.md) |
| ADR-004 | Abstrair os canais de envio de lembretes | 2020-03-10 | Accepted | amended by ADR-011; relates to ADR-003 | [Consultar](./ADR-004-canais-lembrete.md) |
| ADR-005 | Expor a API REST sob `/api/v1` no monólito | 2021-03-02 | Accepted | relates to ADR-006; relates to ADR-012 | [Consultar](./ADR-005-api-v1.md) |
| ADR-006 | Usar Sanctum para autenticação da API | 2021-03-02 | Accepted | relates to ADR-005 | [Consultar](./ADR-006-sanctum-api.md) |
| ADR-007 | Separar processos operacionais e configurar health check | 2021-05-11 | Accepted | relates to ADR-003; relates to ADR-008 | [Consultar](./ADR-007-infraestrutura-distribuida.md) |
| ADR-008 | Usar S3 para anexos e Redis para sessões | 2021-08-10 | Accepted | relates to ADR-007 | [Consultar](./ADR-008-s3-sessoes-redis.md) |
| ADR-009 | Criptografar campos sensíveis e buscar CPF por hash | 2022-05-10 | Accepted | relates to ADR-010 | [Consultar](./ADR-009-criptografia-hash.md) |
| ADR-010 | Unificar tabelas clínicas com `tenant_id` e escopo global | 2022-05-20 | Accepted | supersedes ADR-002; depends on ADR-009 | [Consultar](./ADR-010-tenant-id-escopo-global.md) |
| ADR-011 | Adotar WhatsApp Cloud como canal principal com fallback SMS | 2023-09-12 | Accepted | amends ADR-004 | [Consultar](./ADR-011-whatsapp-fallback.md) |
| ADR-012 | Extrair o cálculo de disponibilidade para serviço compartilhado | 2025-01-21 | Accepted | relates to ADR-005 | [Consultar](./ADR-012-servico-disponibilidade.md) |

## Linha do tempo das decisões

| Data | ADR | Decisão | Impacto arquitetural resumido |
|---|---|---|---|
| 2019-04-02 | ADR-001 | Monólito Laravel com Blade | Define a base do MVP e a apresentação server-rendered. |
| 2019-05-08 | ADR-002 | Schema PostgreSQL por clínica | Isola dados por schema; posteriormente é substituído. |
| 2020-02-12 | ADR-003 | Redis, fila e worker | Separa o processamento de lembretes do disparo síncrono. |
| 2020-03-10 | ADR-004 | Contrato de canais | Desacopla job e provedores de lembrete. |
| 2021-03-02 | ADR-005 | API REST `/api/v1` | Estabelece uma interface versionada no monólito. |
| 2021-03-02 | ADR-006 | Sanctum | Define a autenticação Bearer da API. |
| 2021-05-11 | ADR-007 | Processos operacionais separados | Organiza scheduler, worker, proxy e health check. |
| 2021-08-10 | ADR-008 | S3 e Redis | Separa anexos do filesystem local e sessões da instância. |
| 2022-05-10 | ADR-009 | Criptografia e hash | Protege campos sensíveis e mantém busca por hash. |
| 2022-05-20 | ADR-010 | `tenant_id` e escopo global | Substitui schemas por clínica por tabelas públicas escopadas. |
| 2023-09-12 | ADR-011 | WhatsApp com fallback SMS | Emenda a abstração de canais com opt-in e fallback. |
| 2025-01-21 | ADR-012 | Serviço de disponibilidade | Centraliza cálculo compartilhado para consumidores. |

As datas são as datas atribuídas às decisões/rastros correspondentes. Datas de commits de implementação podem anteceder ou suceder o rastro documental sem alterar a ordem histórica validada.

## Períodos de evolução arquitetural

Os nomes abaixo são classificações retrospectivas desta investigação, não fases oficiais da Horalis.

| Período | Características observadas | ADRs relacionadas | Transformações comprovadas |
|---|---|---|---|
| 2019 — Fundação do MVP e tenancy inicial | Monólito, Blade e isolamento por schema | ADR-001, ADR-002 | Base do produto e separação inicial de dados. |
| 2020 — Processamento de lembretes | Assíncrono e orientado a canais | ADR-003, ADR-004 | Fila/worker e contrato para provedores. |
| 2021 — Interfaces e operação distribuída | API versionada, autenticação e processos separados | ADR-005, ADR-006, ADR-007, ADR-008 | API, Sanctum, scheduler/health check, S3 e Redis. |
| 2022 — Segurança e unificação de tenancy | Proteção de dados e tabelas públicas escopadas | ADR-009, ADR-010 | Criptografia/hash e substituição do isolamento por schema. |
| 2023–2025 — Extensões e centralização | Canal adicional e serviço compartilhado | ADR-011, ADR-012 | WhatsApp/fallback e extração de disponibilidade. |

## Evolução arquitetural

A arquitetura parte de um monólito Laravel com Blade e isolamento por schema. O processamento de lembretes é posteriormente separado em fila/worker e protegido por uma abstração de canais. Em 2021, a interface externa ganha API versionada e Sanctum, enquanto os processos operacionais, armazenamento de anexos e sessões passam a considerar múltiplas instâncias.

Em 2022, criptografia e hash precedem a unificação das tabelas clínicas com `tenant_id`, que substitui o mecanismo por schema. Em 2023, WhatsApp emenda a abstração de canais com fallback SMS. Em 2025, o cálculo de disponibilidade é extraído para um serviço compartilhado. Motivações desconhecidas, execução produtiva e entrega externa não são preenchidas por inferência.

## Situação das decisões

| Status | Quantidade | ADRs |
|---|---:|---|
| Accepted | 11 | ADR-001, ADR-003, ADR-004, ADR-005, ADR-006, ADR-007, ADR-008, ADR-009, ADR-010, ADR-011, ADR-012 |
| Superseded | 1 | ADR-002 |

`Needs Input` não é status. Os candidatos descartados pelos 3 Es também não são ADRs `Rejected`.

### Vigentes e históricas

- Vigentes como decisões aceitas no conjunto reconstruído: ADR-001 e ADR-003–ADR-012, sujeitas às limitações descritas em cada documento.
- Vigente com emenda: ADR-004, emendada por ADR-011.
- Substituída: ADR-002, substituída por ADR-010.
- Depreciadas ou rejeitadas: nenhuma ADR selecionada.

## Grafo de relacionamentos

```mermaid
graph TD
  A1[ADR-001<br/>Monólito Laravel/Blade]
  A2[ADR-002<br/>Schema por clínica]
  A3[ADR-003<br/>Filas de lembretes]
  A4[ADR-004<br/>Canais de lembrete]
  A5[ADR-005<br/>API REST v1]
  A6[ADR-006<br/>Sanctum]
  A7[ADR-007<br/>Infraestrutura distribuída]
  A8[ADR-008<br/>S3 e sessões Redis]
  A9[ADR-009<br/>Criptografia e hash]
  A10[ADR-010<br/>tenant_id e escopo global]
  A11[ADR-011<br/>WhatsApp e fallback]
  A12[ADR-012<br/>Disponibilidade]

  A1 -. relates to .- A2
  A3 -. relates to .- A4
  A5 -. relates to .- A6
  A5 -. relates to .- A12
  A7 -. relates to .- A8
  A7 -. relates to .- A3
  A9 -. relates to .- A10
  A10 -->|supersedes| A2
  A10 -->|depends on| A9
  A11 -->|amends| A4
```

### Legenda dos relacionamentos

- `relates to`: associação não direcional; representada como linha pontilhada.
- `supersedes`: a decisão de origem substitui a decisão de destino.
- `depends on`: a decisão de origem depende da pré-condição de destino.
- `amends`: a decisão de origem emenda a decisão de destino.

Cada par recíproco textual (`superseded by`/`supersedes` e `amended by`/`amends`) aparece uma única vez no grafo normalizado. O grafo possui 12 nós e 10 arestas conceituais. A relação ADR-007–ADR-003, antes omitida, corresponde à declaração existente na ADR-007.

## Candidatos avaliados e descartados

Estes quatro candidatos foram avaliados pela regra dos 3 Es, mas não constituem ADRs e não recebem status `Rejected`.

| Candidato | Evidência | Estrutural | Evidente | Estável | Justificativa |
|---|---|---|---|---|---|
| DEC-CAND-007 — Migração VPS→AWS | EV-SLACK-009; ausência de commit/caminho AWS verificável | INDETERMINADO | NÃO | INDETERMINADO | Relato não delimita implementação arquitetural reproduzível. |
| DEC-CAND-011 — Scout/Meilisearch | EV-GIT-016/017, EV-COD-029..031, EV-SLACK-013/014 | SIM | SIM | NÃO | Três reverts e ausência no BASE demonstram experimento transitório. |
| DEC-CAND-013 — Timeout/tries/backoff SMS | EV-SLACK-017; escopo de código não isolado | NÃO | INDETERMINADO | INDETERMINADO | Ajuste localizado sem impacto estrutural demonstrado. |
| DEC-CAND-014 — Entrypoint/migrate/seed | EV-SLACK-018, EV-GIT-021, EV-COD-037/038 | NÃO | SIM | NÃO | Automação operacional local, não decisão arquitetural duradoura demonstrada. |

Detalhes e fontes: [candidatos descartados](investigacao/candidatos-descartados.md) e [classificação pelos 3 Es](investigacao/classificacao-dos-3-es.md).

## Limitações da reconstrução

O índice não prova todas as decisões da Horalis, nem confirma por si só implantação em produção, execução de migrações, uso efetivo de provedores, desempenho ou cobertura da lista interna do avaliador. As lacunas estão registradas como `Needs Input` e as divergências permanecem nas ADRs e nos registros de investigação.

## Orientação de leitura

Comece pelo catálogo cronológico e siga os links para as ADRs. Use a linha do tempo para a evolução temporal, o grafo para relações formais e a seção de descartes para entender por que determinados rastros não foram promovidos a decisões arquiteturais.

Relatórios metodológicos, auditorias e validações estão em [investigação](investigacao/), [evidências](evidencias/) e [auditoria](auditoria/). Este arquivo é o índice oficial das ADRs; não substitui os documentos individuais.
