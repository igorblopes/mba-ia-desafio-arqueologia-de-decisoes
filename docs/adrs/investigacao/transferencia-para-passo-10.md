# Transferência para o Passo 10 — Ciclo de vida e relações entre decisões

## Referência e resultado

- BASE_COMMIT: `683762ff17c93179b597bb06c703a80d82d82d06`
- Candidatas avaliadas: 16
- Selecionadas para avanço: 12
- Selecionadas com Needs Input: 3 — 008, 009, 012
- Descartadas pelos 3 Es: 4 — 007, 011, 013, 014
- Matriz: [classificacao-dos-3-es.md](classificacao-dos-3-es.md)
- Relatório: [relatorio-de-classificacao-arquitetural.md](relatorio-de-classificacao-arquitetural.md)
- Fichas: [classificacao/](classificacao/)

## Decisões elegíveis

DEC-CAND-001, 002, 003, 004, 005, 006, 008, 009, 010, 012, 015 e 016.

O Passo 10 deve atribuir, quando sustentado, status oficiais e relações oficiais. “Aprovada para ADR” não significa `Accepted`.

## Relações a investigar

- DEC-CAND-009 supersedes DEC-CAND-002 — implementação posterior substitui schema por clínica.
- DEC-CAND-012 amends DEC-CAND-004 — WhatsApp amplia abstração/canais.
- DEC-CAND-010 depends on DEC-CAND-009 — criptografia/conversão condicionam unificação, conforme documentos.
- DEC-CAND-008 relates to/depends on DEC-CAND-015 e DEC-CAND-007 apenas como hipótese contextual; não assumir causalidade.
- DEC-CAND-016 relates to os controllers de agenda/API por extração de responsabilidade.

## Motivações e consequências

Usar as fichas de `consolidacao/`, a matriz consolidada e o catálogo. Motivações comprovadas devem ser separadas de inferências; consequências de produção, desempenho, custo e entrega externa continuam limitadas.

## Descartes preservados

DEC-CAND-007, 011, 013 e 014 devem aparecer no índice futuro como candidatos avaliados e descartados, com justificativas pelos 3 Es. Não devem virar ADRs por conveniência quantitativa.

## Pendências

DIV-001 e DIV-003 permanecem abertas. NI-010..NI-013 tratam execução de migração, produção AWS/S3, provedores e deploy. O Passo 10 deve manter essas lacunas em qualquer ciclo de vida reconstruído.

