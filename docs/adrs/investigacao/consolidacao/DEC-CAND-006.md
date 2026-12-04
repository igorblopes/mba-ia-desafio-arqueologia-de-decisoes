# DEC-CAND-006 — Sanctum para autenticação da API

- Documento: `EV-SLACK-008` menciona JWT considerado e Sanctum escolhido.
- Git/código: `EV-GIT-008/009`, `EV-COD-011..013` mostram dependência, migration, login por token e middleware.
- Conclusão: mecanismo de autenticação implementado independentemente do contrato API.
- Alternativa: JWT é alternativa explicitamente mencionada; não foi implementada na história analisada.
- Consequência: token Bearer e `personal_access_tokens`; revogação/uso do mobile não foram investigados além do contrato local.
- Suficiência: suficiente.

