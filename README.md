# Horalis — Arqueologia de Decisões Arquiteturais

Esta entrega reconstrói, com evidências históricas e técnicas, o porquê de decisões que moldaram a Horalis entre 2019 e 2025 e descreve a arquitetura atual do sistema. O trabalho documenta um legado existente; não implementa funcionalidades nem propõe uma arquitetura futura.

O enunciado original continua disponível no [repositório oficial](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes) e no histórico Git deste fork, a partir do `BASE_COMMIT` abaixo.

## 1. Objetivo e escopo

Foram investigados: rastros em `contexto/`, `docs/ARQUITETURA.md` e postmortems; histórico completo do Git; estados históricos e código atual; decisões candidatas, ciclos, relações e ADRs; arquitetura atual no HEAD; HLD; C4 C1/C2/C3; uso da IA, evidências, correções e limitações.

| Referência | Valor | Finalidade |
|---|---|---|
| `BASE_COMMIT` | `683762ff17c93179b597bb06c703a80d82d82d06` | Preservação do histórico |
| `HEAD_COMMIT` arquitetural | `89ba715711ffdee5c84a49b252d315845ce307cb` | Retrato as-is investigado |
| Fork | `https://github.com/igorblopes/mba-ia-desafio-arqueologia-de-decisoes` | Entrega documentada |

Limites: o aplicativo mobile não está no repositório; produção, HA, autoscaling, execução de migrações, uso efetivo dos provedores e métricas não foram presumidos; a validação foi repetida com Java portátil, conforme o relatório de correção dos gaps.

## 2. Principais resultados

| Indicador | Resultado |
|---|---:|
| ADRs reconstruídas | 12 |
| Candidatos avaliados / descartados | 16 / 4 |
| Afirmações rastreadas | 37 |
| Evidências únicas | 120 |
| Seções do HLD | 10 |
| Diagramas C4 | 3 |
| Sessões / prompts registrados | 25 / 25 |
| Erros reais da IA registrados | 7 |

A Horalis atual é um monólito Laravel/PHP-FPM com painel web e API v1, Nginx, worker e scheduler separados operacionalmente, PostgreSQL, Redis e armazenamento S3 compatível. O container `app` foi detalhado em dez componentes no C3.

## 3. Metodologia efetivamente aplicada

1. Brief, fork, ambiente e metodologia.
2. Rastros documentais, histórico Git e engenharia reversa.
3. Cruzamento de fontes e classificação pela regra dos 3 Es.
4. Ciclos, relações e 12 ADRs MADR.
5. Auditorias epistemológica, estrutural e referencial.
6. Índice, linha do tempo, grafo, arquitetura HEAD e HLD.
7. C4 C1, C2 e C3, validação integrada e consolidação de rastreabilidade.

Regra dos 3 Es: uma decisão precisava ser Estrutural, Evidente e Estável. A cadeia foi:

```text
Fonte original → Evidência → Afirmação → Decisão candidata → ADR → HLD/C4
```

Fatos, inferências, hipóteses, divergências e `Needs Input` foram mantidos separados. Consulte a [metodologia](docs/adrs/planejamento/metodologia-de-investigacao.md) e a [matriz global](docs/adrs/evidencias/matriz-de-rastreabilidade-global.md).

## 4. Ferramentas de IA e papéis

| Ferramenta | Papel registrado |
|---|---|
| Codex desktop | Investigação documental/Git/código, arquitetura HLD/C4 e auditoria |
| PowerShell e Git | Commits, hashes, caminhos, diffs e restrições |
| `apply_patch` | Edição controlada dos artefatos |
| Kroki/PlantUML e inspeção de imagens | Renderização remota e inspeção visual |

Não há registro verificável de subagentes, plugins externos, versão exata do modelo ou revisão humana formal.

## 5. Prompts efetivamente utilizados

Os objetivos e resultados estão no [registro de prompts](docs/adrs/auditoria/registro-de-prompts.md). Os trechos abaixo foram recuperados dos briefs das sessões PROMPT-020 e PROMPT-021:

### PROMPT-020 — C4 Nível 3

```text
# Passo 20 — Elaboração e validação do C4 Nível 3 — Componentes

Atue como um arquiteto de software sênior, especialista em modelo C4, Component Diagrams, C4-PlantUML, engenharia reversa de sistemas legados, arquitetura de aplicações, PHP, Laravel, modularização, distribuição de responsabilidades, dependências internas e documentação arquitetural.
```

Resultado: dez componentes e 26 relações no C3.

### PROMPT-021 — Validação integrada

```text
# Passo 21 — Validação integrada dos diagramas C4 e do HLD

Atue como um arquiteto de software sênior e auditor independente, especialista em modelo C4, C4-PlantUML, High Level Design (HLD), Architecture Decision Records (ADRs), engenharia reversa de sistemas legados, documentação arquitetural, análise estática de código, rastreabilidade e validação integrada de arquitetura.
```

Resultado: 28 gates; inconsistência de fronteira do S3 corrigida; C1/C2/C3 re-renderizados.

Os briefs integrais e logs privados não foram arquivados no repositório; os trechos são os textos comprováveis disponibilizados para esta entrega.

## 6. Erros reais da IA identificados e corrigidos

Os sete erros estão no [registro de erros](docs/adrs/auditoria/registro-de-erros-da-ia.md). Dois selecionados:

### ERRO-001 — Contagem de evidências

O registro indicava 87 evidências. A soma direta demonstrou 90: 3 DOC, 4 ATA, 19 SLACK, 2 EMAIL, 3 PM, 21 GIT e 38 COD. Estado, catálogo e relatórios foram corrigidos e revalidados.

### ERRO-006 — Fronteira do S3 no C4

O C2 colocava S3 dentro da fronteira, enquanto C1, C3 e HLD o tratavam como dependência externa. A auditoria mudou `ContainerDb` para `ContainerDb_Ext`, atualizou matrizes/catalogação e re-renderizou os três diagramas.

Ambos possuem resultado original, evidência refutadora, correção e revalidação; não são exemplos sintéticos.

## 7. Evolução arquitetural

Em 2019: monólito Laravel/Blade e isolamento por schema. Em 2020: fila Redis, worker e abstração de canais. Em 2021: API v1, Sanctum, processos separados, S3 e Redis para sessões. Em 2022: criptografia/hash e substituição do schema por `tenant_id`. Em 2023: WhatsApp com fallback SMS. Em 2025: disponibilidade centralizada em serviço compartilhado.

Consulte o [índice das ADRs](docs/adrs/README.md), [linha do tempo](docs/adrs/investigacao/linha-do-tempo.md), [grafo](docs/adrs/README.md#grafo-de-relacionamentos) e [candidatos descartados](docs/adrs/investigacao/candidatos-descartados.md).

## 8. Arquitetura atual

- [HLD](docs/HLD.md);
- [C1 — Contexto](docs/c4/horalis-c1.puml);
- [C2 — Containers](docs/c4/horalis-c2.puml): Nginx, app, worker, scheduler, PostgreSQL, Redis e S3 externo;
- [C3 — Componentes](docs/c4/horalis-c3.puml): dez componentes do `app`.

O S3 é serviço da topologia de referência/Compose, mas externo à fronteira da Horalis nos três níveis. Mecanismos históricos obsoletos não são representados como atuais.

## 9. Entregáveis e rastreabilidade

- ADRs e índice: [`docs/adrs/`](docs/adrs/) e [`docs/adrs/README.md`](docs/adrs/README.md);
- evidências: [`docs/adrs/evidencias/`](docs/adrs/evidencias/);
- catálogo integrado: [catalogo-arquitetural-integrado.md](docs/adrs/investigacao/catalogo-arquitetural-integrado.md);
- rastreabilidade global: [matriz-de-rastreabilidade-global.md](docs/adrs/evidencias/matriz-de-rastreabilidade-global.md);
- auditorias e uso da IA: [`docs/adrs/auditoria/`](docs/adrs/auditoria/), [auditoria adversarial](docs/adrs/auditoria/relatorio-de-auditoria-adversarial.md), [validação global](docs/adrs/auditoria/relatorio-de-validacao-global.md), [homologação em clone limpo](docs/adrs/auditoria/relatorio-de-homologacao-clone-limpo.md), [execução do fluxo oficial](docs/adrs/auditoria/relatorio-de-execucao-do-fluxo-oficial.md), [auditoria final](docs/adrs/auditoria/relatorio-final-de-auditoria.md), [evidências para README](docs/adrs/auditoria/evidencias-para-o-readme.md) e [relatório](docs/adrs/auditoria/relatorio-de-rastreabilidade-e-uso-da-ia.md).

## 10. Validação e reprodução

```bash
git clone https://github.com/igorblopes/mba-ia-desafio-arqueologia-de-decisoes.git
cd mba-ia-desafio-arqueologia-de-decisoes
git rev-parse --is-shallow-repository
git merge-base --is-ancestor 683762ff17c93179b597bb06c703a80d82d82d06 main
```

Com Java e o JAR oficial do PlantUML:

```bash
java -version
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

Validação repetida com Temurin JRE 21.0.13.1+2 e PlantUML 1.2026.10: os três arquivos individualmente e o comando global retornaram código 0. Os includes C4 são resolvidos pela biblioteca distribuída no JAR. Java pode ser instalado ou extraído de um runtime portátil oficial; coloque seu executável no PATH e execute os comandos acima. O JAR pode ser obtido nas [releases oficiais](https://github.com/plantuml/plantuml/releases). Binários e imagens de teste ficam fora da entrega.

A execução da aplicação não é necessária para os critérios e não foi tratada como validação de produção.

## 11. Limitações e informações desconhecidas

- ausência de desenvolvedores originais, conversas privadas e logs completos;
- consumidor mobile não versionado;
- produção, HA, autoscaling, ownership/buckets S3 e entrega efetiva de provedores não comprovados;
- execução de migrations, métricas, tracing e políticas externas desconhecidos;
- versão exata do modelo, prompts integrais e revisão humana formal não arquivados;
- cobertura da lista interna e julgamento final dependem do avaliador; isso não constitui ausência de documentação local.

Veja [Divergências](docs/adrs/investigacao/divergencias.md), [Needs Input](docs/adrs/investigacao/needs-input.md) e os [relatórios de auditoria](docs/adrs/auditoria/).

## 12. Ordem recomendada de leitura

1. Este README.
2. [Índice das ADRs](docs/adrs/README.md) e ADRs em ordem numérica.
3. [HLD](docs/HLD.md).
4. C1, C2 e C3.
5. [Matriz global](docs/adrs/evidencias/matriz-de-rastreabilidade-global.md).
6. Auditorias, divergências, Needs Input e registros de IA.

## 13. Organização do repositório

```text
README.md
docs/
├── HLD.md
├── c4/horalis-c1.puml, horalis-c2.puml, horalis-c3.puml
└── adrs/
    ├── README.md
    ├── ADR-001-*.md ... ADR-012-*.md
    ├── planejamento/, agentes/, prompts/, templates/
    ├── investigacao/, evidencias/, auditoria/
```

## 14. Status da entrega

Os gaps documentais identificados foram corrigidos e os três diagramas passaram na compilação PlantUML individual e global. Consulte a [revalidação dos gaps](docs/adrs/auditoria/revalidacao-dos-gaps.md), que substitui os pareceres locais anteriores nos itens corrigidos. A publicação das correções e a avaliação externa permanecem etapas distintas. Logs integrais, versão exata do modelo e revisão humana formal não são exigências adicionais do enunciado.
