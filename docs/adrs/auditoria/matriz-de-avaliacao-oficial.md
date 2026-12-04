# Matriz de avaliação oficial — Passo 27

Referência avaliada: `545068111244d0af3a76aa12f665c07a47cdec4c`. Os resultados abaixo foram obtidos no clone independente do fluxo oficial; relatórios anteriores foram usados como localização, não como substitutos dos checks executados.

| Etapa | Verificação oficial | Procedimento executado | Resultado observado | Situação |
|---|---|---|---|---|
| E01 | Clone completo e restrições Git | Clone `--no-local`, status, alternates, partial clone, histórico, ancestralidade, fsck e diff protegido | Clone reproduzido; `HEAD` exato; não shallow; fsck sem saída; protected diff vazio | PASS |
| E02 | Quantidade/numeração/ordenação ADR | Listagem direta de `docs/adrs/ADR-*.md`, contagem, nomes e datas | 12 ADRs, `ADR-001..ADR-012`, cronologia contínua | PASS |
| E03 | Metadados/estrutura/datas/evidências | Parser de status/data/seções, extração e `git cat-file` dos hashes | Estrutura presente; 29 hashes de commit citados e válidos | PASS |
| E04 | Decisões, relações, descartes e lacunas | Conferência dos registros de candidatos, índice, grafo, divergências e Needs Input | 4 descartes; relações e lacunas disponíveis; sem nova inconsistência detectada | PASS |
| E05 | Arquitetura atual | Conferência direta de HLD, C1/C2/C3 e arquivos do HEAD candidato | HLD com 10 seções; três C4 presentes; consistência semântica preservada | PASS |
| E06 | Rastreabilidade e evidências | Conferência do catálogo/matrizes e presença das cadeias de rastreabilidade | Catálogo e matrizes disponíveis; 120 IDs e 36 afirmações declarados pelos artefatos | PASS COM RESSALVAS |
| E07 | C4 e PlantUML | Tentativa de preparar/executar validação individual e global | Java ausente; Docker sem daemon; comando não executado | BLOCKED |
| E08 | README e uso da IA | Leitura do README candidato, blocos, registros, links e limitações | 2 prompts em blocos, 2 erros reais, transparência e links válidos | PASS |

## Critérios oficiais associados

| Critério | Resultado |
|---|---|
| 8–16 ADRs válidas | PASS — 12 |
| Numeração e cronologia | PASS |
| Evidências com hashes/caminhos | PASS — 29 hashes válidos |
| Índice, timeline e grafo | PASS semântico |
| Quatro candidatos descartados | PASS |
| HLD com dez seções | PASS |
| C1/C2/C3 disponíveis | PASS estrutural/semântico |
| Compilação PlantUML | BLOCKED |
| Dois prompts no README | PASS |
| Dois erros reais com evidência/correção | PASS |
| Arquivos protegidos preservados | PASS |
| Cobertura exata da lista interna | PENDING EXTERNAL VALIDATION |

Não foi declarado fluxo oficial integralmente aprovado porque E07 é um requisito obrigatório não executado.
