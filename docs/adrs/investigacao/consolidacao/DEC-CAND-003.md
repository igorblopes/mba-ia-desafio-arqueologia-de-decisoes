# DEC-CAND-003 — Redis, fila e worker para lembretes

- Documentos: `EV-SLACK-001/003/004` relatam cron síncrono, duplicidade/lentidão e escolha Redis/worker.
- Git/código: `EV-GIT-004..006`, `EV-COD-006..008` comprovam worker, dispatch, fila `notificacoes` e `Cache::add`.
- Conclusão: mudança de processamento implementada e corroborada.
- Alternativas documentadas: database queue e SQS foram mencionados; não há evidência de adoção.
- Consequências: processamento assíncrono e guards de duplicidade; entrega exatamente uma vez e desempenho não comprovados.
- Suficiência: suficiente, com limites operacionais explícitos.

