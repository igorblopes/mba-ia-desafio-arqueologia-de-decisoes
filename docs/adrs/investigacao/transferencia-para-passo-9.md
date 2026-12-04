# Transferência para o Passo 9 — Classificação pelos 3 Es

## Referência

- BASE_COMMIT: `683762ff17c93179b597bb06c703a80d82d82d06`
- Evidências consolidadas: 90
- Afirmações rastreáveis: 36 (`AF-001..AF-036`)
- Candidatas consolidadas: 16
- Relatório: [consolidacao-das-evidencias.md](consolidacao-das-evidencias.md)
- Matriz: [matriz-consolidada-de-evidencias.md](../evidencias/matriz-consolidada-de-evidencias.md)
- Fichas: [consolidacao/](consolidacao/)

## Candidatas com evidência suficiente para iniciar avaliação

DEC-CAND-001, 002, 003, 004, 005, 006, 008, 009, 010, 011, 012, 014, 015 e 016 possuem implementação ou descontinuação tecnicamente demonstrada, com limitações registradas.

## Candidatas insuficientes ou cautelosas

- DEC-CAND-007: migração AWS é documental; o código comprova apenas preparações relacionadas.
- DEC-CAND-013: ajustes de resiliência não foram isolados em investigação própria.
- DEC-CAND-014/015/016: avaliar se o escopo é arquitetural ou operacional/localizado.

## Indícios para os critérios

- Estrutural: tenancy, filas, API/auth, armazenamento, criptografia e canais afetam limites/componentes múltiplos.
- Evidente: essas candidatas possuem documentos, commits e/ou código associado, conforme matriz.
- Estável: tenancy global, filas, API, S3, criptografia e canais aparecem no BASE; Meili é descontinuado; entrypoint e disponibilidade exigem avaliação de escopo.

Esses são indícios, não classificação final.

## Divergências e Needs Input

DIV-001 (economia da unificação) permanece aberta. DIV-003 e NI-010..NI-013 preservam dúvidas sobre execução em produção, migração, provedores e deploy. Não transformar essas lacunas em fatos.

## Relações

REL-001: DEC-CAND-009 supersedes DEC-CAND-002. REL-007: WhatsApp amends canais. REL-008: disponibilidade extrai responsabilidade dos controllers. REL-002/003/004/005 permanecem dependências/associações com justificativas na matriz.

## Regras para o Passo 9

Não agrupar ou separar candidatas por meta numérica. Não tratar implementação como motivação. Não tratar potencial de tecnologia como consequência. Usar pelo menos um commit e um caminho substantivo por eventual ADR e preservar candidatos descartados, especialmente DEC-CAND-011.
