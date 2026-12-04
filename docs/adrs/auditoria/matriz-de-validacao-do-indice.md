# Matriz de validação do índice oficial — Passo 14

| Categoria | Esperado | Encontrado | Divergências | Resultado |
|---|---:|---:|---|---|
| ADRs no catálogo | 12 | 12 | 0 | PASS |
| Nós do grafo | 12 | 12 | 0 | PASS |
| Relações conceituais normalizadas | 9 | 9 | O preliminar tinha 7; corrigido | PASS |
| Relações representadas | 9 | 9 | 0 | PASS |
| Relações adicionais indevidas | 0 | 0 | 0 | PASS |
| Relações omitidas | 0 | 0 | 0 | PASS |
| Candidatos descartados | 4 | 4 | 0 | PASS |
| Links do catálogo | 12 | 12 | 0 | PASS |
| Status no catálogo | 12 | 12 | 0 | PASS |
| Datas no catálogo | 12 | 12 | 0 | PASS |

## Relações normalizadas

| Origem | Tipo | Destino | Fonte |
|---|---|---|---|
| ADR-001 | relates to | ADR-002 | Metadados/ADR |
| ADR-003 | relates to | ADR-004 | Metadados/ADR |
| ADR-005 | relates to | ADR-006 | Metadados/ADR |
| ADR-005 | relates to | ADR-012 | Metadados/ADR |
| ADR-007 | relates to | ADR-008 | Metadados/ADR |
| ADR-009 | relates to | ADR-010 | Metadados/ADR |
| ADR-010 | supersedes | ADR-002 | Metadados/ADR |
| ADR-010 | depends on | ADR-009 | Metadados/ADR |
| ADR-011 | amends | ADR-004 | Metadados/ADR |

## Verificações

- Catálogo extraído diretamente das 12 ADRs: PASS.
- Ordem cronológica e correspondência de títulos, datas e status: PASS.
- Cobertura dos nós e das relações: PASS.
- Direção semântica: PASS; `depends on` é ADR-010 → ADR-009.
- Reciprocidade de substituição e emenda: PASS.
- Mermaid local: PASS, sintaxe aceita pelo parser utilizado.
- Renderização remota no GitHub: não homologada nesta sessão; registrada como limitação de verificação externa.
