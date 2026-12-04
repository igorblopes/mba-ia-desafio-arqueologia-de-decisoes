# Grafo preliminar de decisões — superseded pelo grafo oficial do índice

```mermaid
graph TD
  A1[ADR-001 Monólito/Blade]
  A2[ADR-002 Schema por clínica]
  A3[ADR-003 Filas/lembretes]
  A4[ADR-004 Canais/SMS]
  A5[ADR-005 API v1]
  A6[ADR-006 Sanctum]
  A7[ADR-007 Infra distribuída]
  A8[ADR-008 S3/sessões]
  A9[ADR-009 Criptografia/hash]
  A10[ADR-010 tenant_id/escopo]
  A11[ADR-011 WhatsApp/fallback]
  A12[ADR-012 Disponibilidade]
  A10 -->|supersedes| A2
  A2 -.->|superseded by| A10
  A10 -->|depends on| A9
  A11 -->|amends| A4
  A4 -.->|amended by| A11
  A3 ---|relates to| A4
  A8 ---|relates to| A7
  A12 ---|relates to| A5
  A1 ---|relates to| A2
  A5 ---|relates to| A6
  A9 ---|relates to| A10
```

As arestas tracejadas representam a reciprocidade textual de `superseded by`, `amended by` ou a direção inversa de `depends on`; a matriz é a fonte normativa do grafo.

Validação do Passo 13: o grafo foi comparado à matriz e às ADRs finais; não há nós ausentes, autorrelacionamentos ou ciclos inválidos.

No Passo 14, o README oficial normaliza os pares recíprocos em uma única aresta e inclui as relações `relates to` ADR-001/ADR-002 e ADR-009/ADR-010 que estavam declaradas nas ADRs, mas ausentes da matriz preliminar.

