# Transferência para o Passo 11 — Elaboração das ADRs MADR

## Conjunto e ordem

O conjunto preparado contém 12 futuras ADRs, numeradas cronologicamente de ADR-001 a ADR-012. O mapeamento completo está em [mapeamento-das-adrs.md](mapeamento-das-adrs.md), os metadados em [metadados-das-adrs.md](metadados-das-adrs.md) e os ciclos em [ciclo-de-vida/](ciclo-de-vida/).

## Status oficiais preparados

- ADR-001, ADR-003..ADR-012: `Accepted`.
- ADR-002: `Superseded`, com `superseded by` ADR-010.
- Não há `Proposed`, `Rejected` ou `Deprecated` entre as selecionadas.
- `Needs Input` é limitação, não status.

## Relações oficiais

- ADR-010 `supersedes` ADR-002; ADR-002 `superseded by` ADR-010.
- ADR-011 `amends` ADR-004; ADR-004 `amended by` ADR-011.
- ADR-010 `depends on` ADR-009.
- ADR-003/004/007/008/005/006/012 possuem associações ou dependências conforme a matriz.

## Evidências e escrita

Cada futura ADR possui data, commit/caminho, evidências documentais quando disponíveis, contexto, problema, motivação comprovada, alternativas identificadas, decisão, consequências, divergências e limitações preparadas. O redator deve consultar a ficha de ciclo de vida e a ficha de consolidação da candidata.

## Candidatas descartadas

DEC-CAND-007, 011, 013 e 014 não devem ser transformadas em ADRs. Devem ser preservadas no futuro índice como candidatos avaliados e descartados, com justificativas pelos 3 Es.

## Pendências

DIV-001 e DIV-003 permanecem abertas. NI-010..NI-013 permanecem sobre execução de migrações, ambiente AWS/S3, provedores e deploy. Não preencher essas lacunas durante a redação.

## Limites

Ainda não foram produzidas ADRs definitivas, índice, HLD ou C4. O Passo 11 deve usar o formato MADR e manter os status/relacionamentos preparados sem criar novos fatos históricos.

