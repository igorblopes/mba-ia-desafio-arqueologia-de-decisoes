# Matriz de validação C4 Nível 1 — Passo 18

| Gate | Resultado inicial | Correções | Resultado final |
|---|---|---|---|
| VC1 — Referência arquitetural | PASS | Nenhuma | PASS |
| VC2 — PlantUML/C4 | BLOCKED | Java e Docker indisponíveis localmente | PASS remoto via Kroki/PlantUML; execução local permanece BLOCKED |
| VC3 — Sistema e fronteira | PASS | Nenhuma | PASS |
| VC4 — Atores | PASS | Nenhuma | PASS |
| VC5 — Sistemas externos | PASS | Nenhuma | PASS |
| VC6 — Relações e direções | PASS | Nenhuma | PASS |
| VC7 — Abstração C4 N1 | PASS | Nenhuma | PASS |
| VC8 — Correspondência HLD/ADRs | PASS | Nenhuma | PASS |
| VC9 — Rastreabilidade | PASS | Nenhuma | PASS |
| VC10 — Auditoria adversarial | PASS | Nenhuma | PASS |
| VC11 — Continuidade C4 N2 | PASS | Nenhuma | PASS |
| VC12 — Integridade Git | PASS | Nenhuma | PASS |

## Cobertura

| Categoria | Esperado | Representado | Omitido | Indevido | Resultado |
|---|---:|---:|---:|---:|---|
| Sistema de interesse | 1 | 1 | 0 | 0 | PASS |
| Atores | 2 | 2 | 0 | 0 | PASS |
| Sistemas externos | 5 | 5 | 0 | 0 | PASS |
| Relacionamentos | 7 | 7 | 0 | 0 | PASS |

## Validação técnica

| Verificação | Comando/procedimento | Código de saída | Resultado |
|---|---|---:|---|
| PlantUML local | `java -jar ... -checkonly docs/c4/horalis-c1.puml` | Não executável | BLOCKED: Java ausente |
| Docker PlantUML | `docker ... plantuml` | Não executável | BLOCKED: daemon indisponível |
| Parser/renderização remota | Kroki/PlantUML via POST do arquivo | 200 | PASS; PNG gerado |
| Inspeção visual | Inspeção do PNG renderizado | — | PASS; elementos e relações legíveis |

## Parecer de homologação

Os gates semânticos, de cobertura, rastreabilidade e integridade Git estão PASS. A renderização remota está PASS. A homologação técnica local permanece BLOCKED porque o comando PlantUML com Java e a alternativa Docker não puderam ser executados neste ambiente.
