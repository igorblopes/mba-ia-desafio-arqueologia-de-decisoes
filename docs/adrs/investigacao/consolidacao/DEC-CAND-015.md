# DEC-CAND-015 — Scheduler, proxy e healthcheck

- Documentos: `EV-SLACK-009/010` fornecem contexto de escala/instâncias, não prova completa de cada componente.
- Git/código: `EV-GIT-010`, `EV-COD-014..016` comprovam proxy confiável, scheduler separado e healthcheck; Compose atual também separa worker.
- Conclusão: componentes operacionais foram implementados; deve ser separado da alegação AWS de DEC-CAND-007.
- Alternativas: não há registro suficiente para reconstruir todas as opções.
- Consequência: processos e sinais operacionais separados; disponibilidade real não demonstrada.
- Suficiência: suficiente para avaliar componentes, pendente quanto a relevância estrutural.

