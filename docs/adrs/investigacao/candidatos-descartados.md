# Candidatos descartados

| Candidato ID | Alteração | Evidência | Estrutural | Evidente | Estável | Justificativa |
|---|---|---|---|---|---|---|
| DEC-CAND-007 | Migração VPS→AWS | EV-SLACK-009; ausência de commit/caminho AWS verificável | INDETERMINADO | NÃO | INDETERMINADO | Relato não delimita implementação reproduzível; insuficiente para ADR |
| DEC-CAND-011 | Experimento Scout/Meilisearch | EV-GIT-016/017, EV-COD-029..031, EV-SLACK-013/014 | SIM | SIM | NÃO | Três reverts e ausência no BASE demonstram caráter transitório |
| DEC-CAND-013 | Timeout/tries/backoff SMS | EV-SLACK-017; escopo de código não isolado | NÃO | INDETERMINADO | INDETERMINADO | Ajuste localizado sem impacto estrutural demonstrado |
| DEC-CAND-014 | Entrypoint/migrate/seed | EV-GIT-021, EV-COD-037/038, EV-SLACK-018 | NÃO | SIM | NÃO | Automação operacional local, não decisão arquitetural duradoura |

## Consolidação de rastreabilidade — Passo 22

Os quatro descartes oficiais continuam fundamentados pela regra dos 3 Es. Os 16 candidatos investigados permanecem identificados nos registros correspondentes; nenhum descarte foi convertido artificialmente em ADR.
