# Matriz de validação C4 Nível 2 — Passo 19

| Gate | Resultado inicial | Correções | Resultado final |
|---|---|---|---|
| VC2-01 — Referência arquitetural | PASS | Nenhuma | PASS |
| VC2-02 — PlantUML/C4 Container | BLOCKED local | Render remoto via Kroki | PASS remoto; local BLOCKED |
| VC2-03 — Fronteira Horalis | FAIL na auditoria integrada | S3 movido para `ContainerDb_Ext`, alinhando C1/C3/HLD | PASS |
| VC2-04 — Inventário de containers | PASS | Nenhuma | PASS; 7/7 |
| VC2-05 — Tecnologias e responsabilidades | PASS | Nenhuma | PASS; 7/7 |
| VC2-06 — Unidades de execução | PASS | Compartilhamento de imagem explicitado | PASS |
| VC2-07 — Armazenamentos | PASS | S3 ownership limitado ao Compose | PASS |
| VC2-08 — Assíncrono e scheduler | PASS | Nenhuma | PASS |
| VC2-09 — Relações internas | PASS | Nenhuma | PASS |
| VC2-10 — Relações externas | PASS | Worker detalhado para provedores | PASS |
| VC2-11 — Protocolos e direções | PASS | Nenhuma | PASS |
| VC2-12 — Consistência C4 N1/HLD/ADRs | PASS | Nenhuma | PASS |
| VC2-13 — Rastreabilidade | PASS | Nenhuma | PASS |
| VC2-14 — Auditoria adversarial | PASS | Nenhuma | PASS |
| VC2-15 — Continuidade Nível 3 | PASS | `app` selecionado | PASS |
| VC2-16 — Integridade Git | PASS | Nenhuma | PASS |

## Matriz de cobertura

| Categoria | Esperado | Representado | Omitido | Indevido | Resultado |
|---|---:|---:|---:|---:|---|
| Containers | 7 | 7 | 0 | 0 | PASS |
| Atores | 2 | 2 | 0 | 0 | PASS |
| Sistemas externos | 4 | 4 | 0 | 0 | PASS |
| Relacionamentos | 12 | 12 | 0 | 0 | PASS |
| Protocolos nas relações | 12 | 12 | 0 | 0 | PASS |

## Validação técnica

| Verificação | Procedimento | Código de saída | Resultado |
|---|---|---:|---|
| Java | `java -version` | Não executável | BLOCKED: Java ausente |
| PlantUML local | `java -jar plantuml.jar -checkonly docs/c4/horalis-c2.puml` | Não executável | BLOCKED |
| Docker PlantUML | daemon Docker | Não executável | BLOCKED: daemon indisponível |
| Render remoto | Kroki/PlantUML POST | 200 | PASS |
| Inspeção visual | PNG renderizado | — | PASS |
| Regressão C4 N1 | Render remoto de `horalis-c1.puml` | 200 | PASS |

O status global permanece INCOMPLETO por requisito local não executado, apesar do PASS remoto e semântico.
