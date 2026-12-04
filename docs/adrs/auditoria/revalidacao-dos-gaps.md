# Revalidação dos gaps da entrega

## Escopo e precedência

Esta revisão corrige falhas demonstradas na comparação direta com o enunciado original. Os resultados abaixo substituem os pareceres anteriores sobre grafo, linkagem do HLD, alternativas, divergência e protocolos. Relatórios dos Passos 18–28 permanecem como registros das execuções da época, não como prova de que o estado corrigido foi publicado ou julgado pelo avaliador.

## Correções aplicadas

| Gap | Correção | Fonte/verificação |
|---|---|---|
| Grafo omitia ADR-007–ADR-003 | Relação incluída; total corrigido para 10 relações normalizadas | Declarações nas ADRs comparadas com arestas Mermaid |
| HLD não linkava ADR-008 | Link explícito para a escolha vigente de anexos/sessões | ADR-008 e Compose |
| Alternativa de header omitida | ADR-005 descreve header versus URL e razões registradas | Slack arquitetura, linhas 80–93 |
| Alternativas de tenancy incompletas | ADR-010 explicita paralelismo, banco por clínica e RLS, com razões de rejeição | Ata 20/05/2022 |
| Divergência sem fonte adotada | ADR-010 adota ata contemporânea para motivação, preservando Slack retrospectivo | Ata e Slack geral, linhas 103–105 |
| HTTPS de entrada não comprovado | C1/C2/C3 representam HTTP/JSON na entrada; APIs dos provedores continuam HTTPS | Compose 8080:80 e Nginx listen 80 |
| PlantUML não executado | Runtime Java portátil preparado; execução individual e global efetiva | Temurin 21.0.13.1+2; PlantUML 1.2026.10 |
| README e pareceres desatualizados | Estado atual separado de bloqueios históricos e registros posteriores | Git local/remoto e relatório desta revisão |

## Granularidade das decisões

A ADR-008 explicita que agrupa mecanismos da mesma resposta ao incidente de estado local com duas instâncias e que não conta como duas decisões para cobertura. A ADR-012 explicita o critério de mudança duradoura da responsabilidade compartilhada entre consumidores; não transforma toda refatoração em decisão arquitetural. Nenhum desses julgamentos garante correspondência com a lista interna do avaliador.

## Ambiente reproduzível

Runtime extraído fora do repositório, sem instalação global: Eclipse Temurin JRE 21.0.13.1+2, Windows x64. O ZIP oficial foi obtido via API Adoptium e seu SHA-256 conferido: `e15ee1e54a5a3b38027a09cedfa87bc3348d7dd3ce50866dd3d9671d7fffc6c1`.

PlantUML: versão 1.2026.10, commit de build a00edda. Os includes `<C4/...>` são resolvidos pela distribuição no JAR, sem copiar bibliotecas para o repositório.

Com Java no PATH e o JAR oficial disponível:

```bash
java -jar plantuml.jar -checkonly docs/c4/horalis-c1.puml
java -jar plantuml.jar -checkonly docs/c4/horalis-c2.puml
java -jar plantuml.jar -checkonly docs/c4/horalis-c3.puml
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

Os quatro comandos foram executados com o caminho absoluto do runtime portátil. As quatro execuções retornaram código 0.

## Limites e publicação

## Resultado dos checks locais

12 ADRs, 29 hashes completos, 48 referências de caminhos e 10 relações conceituais verificadas; 89 links dos entregáveis principais conferidos, com zero quebrados. Numeração/datas em ordem, ancestralidade exit 0, diferença em caminhos protegidos vazia e `git diff --check` aprovado. A comparação do grafo normaliza os pares recíprocos e distingue associação, dependência, emenda e substituição.

## Estado externo

| Item antes bloqueado ou incorreto | Estado após correção |
|---|---|
| CA-IDX-002 — coerência do grafo | PASS local: 10 relações comparadas às declarações das ADRs |
| CA-HLD-003 — links para ADRs vigentes | PASS local: ADR-008 incluída e links verificados |
| CA-ADR-010 — divergência de motivos | Fonte adotada e justificativa explícitas na ADR-010 |
| CA-C4-002 — compilação | PASS: C1, C2, C3 e comando global, todos exit 0 |
| CA-C4-003 — protocolos | HTTP comprovado na entrada; HTTPS preservado nos provedores externos |
| Publicação | Fork público confirmado; estas alterações ainda dependem de publicação |

A lista interna do avaliador é uma limitação de julgamento externo, não um defeito local corrigível nem fundamento para garantir aprovação integral. A conferência da renderização do Mermaid no GitHub deve ser feita após publicar o estado corrigido.

O fork foi confirmado público, com branch padrão main; na revisão anterior o remoto e o local correspondiam a 7a170d6. As alterações desta correção são posteriores e exigem nova publicação para serem vistas por terceiros. A publicação final não é declarada por este relatório.

Logs integrais de IA, versão exata do modelo e revisão humana formal não são critérios obrigatórios adicionais do enunciado. As limitações sobre a lista interna, histórico motivacional desconhecido e topologia produtiva permanecem explicitadas, sem impedir a descrição do código disponível.

## Parecer

Gaps locais corrigidos, com compilação PlantUML aprovada. A verificação complementar em clone novo deve usar o commit que contém estas correções; o hash e o resultado dessa execução são informados na resposta de entrega, evitando autorreferência do próprio commit.
