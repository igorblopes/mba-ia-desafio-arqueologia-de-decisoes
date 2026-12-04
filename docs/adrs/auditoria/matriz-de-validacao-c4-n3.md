# Matriz de validação C4 Nível 3 — Passo 20

| Gate | Resultado inicial | Correções | Resultado final |
|---|---|---|---|
| VC3-01 — Referência arquitetural | PASS | Nenhuma | PASS |
| VC3-02 — PlantUML/C4 Component | BLOCKED local | Render remoto via Kroki | PASS remoto; local BLOCKED |
| VC3-03 — Container expandido | PASS | `app` confirmado no C2 e código | PASS |
| VC3-04 — Inventário de componentes | PASS | Agrupamento por capacidade revisado | PASS; 10/10 |
| VC3-05 — Granularidade | PASS | Classes/jobs individuais excluídos | PASS |
| VC3-06 — Pontos de entrada | PASS | Web/API reunidos em `entrada` | PASS |
| VC3-07 — Persistência e integrações | PASS | PostgreSQL, S3, Redis e provedores rastreados | PASS |
| VC3-08 — Dependências internas | PASS | 26 relações conferidas | PASS |
| VC3-09 — Consistência C1/C2/HLD | PASS | Nenhuma | PASS |
| VC3-10 — Rastreabilidade | PASS | Nenhuma | PASS |
| VC3-11 — Auditoria adversarial | PASS | Nenhuma | PASS |
| VC3-12 — Regressão dos diagramas | BLOCKED local | Render remoto dos três níveis | PASS remoto; local BLOCKED |
| VC3-13 — Continuidade Passo 21 | PASS | Validação integrada reservada | PASS preparatório |
| VC3-14 — Integridade Git | PASS | Nenhuma | PASS |

## Cobertura

| Categoria | Esperado | Representado | Omitido | Indevido | Resultado |
|---|---:|---:|---:|---:|---|
| Componentes | 10 | 10 | 0 | 0 | PASS |
| Dependências internas | 14 | 14 | 0 | 0 | PASS |
| Relações externas | 12 | 12 | 0 | 0 | PASS |
| Elementos/rastreabilidade | 20 | 20 | 0 | 0 | PASS |

## Validação técnica

| Verificação | Procedimento | Código de saída | Resultado |
|---|---|---:|---|
| Java | `java -version` | Não executável | BLOCKED: Java ausente |
| C1/C2/C3 local | `java -jar plantuml.jar -checkonly ...` | Não executável | BLOCKED |
| Validação global local | comando PlantUML global do brief | Não executável | BLOCKED |
| Renderização remota dos três níveis | Kroki/PlantUML POST | 200/200/200 | PASS |
| Inspeção visual C3 | PNG renderizado | — | PASS |

O status formal permanece INCOMPLETO pela exigência não executada de validação local/global com Java ou Docker.
