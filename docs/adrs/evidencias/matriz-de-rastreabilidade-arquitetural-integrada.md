# Matriz de rastreabilidade arquitetural integrada — Passo 21

| Dimensão | Código/HEAD | HLD | C4 | Evidências | Resultado |
|---|---|---|---|---|---|
| Sistema e fronteira | Rotas, Docker, app | §§1–2 | C1/C2/C3 | EV-HEAD-001, 004, 006 | PASS |
| Web/API | `routes/web.php`, `routes/api.php` | §§1, 6 | C1→nginx→app→entrada | EV-HEAD-012, 013 | PASS |
| Persistência | config, models, migrations | §§2, 5 | postgres + persistencia | EV-HEAD-007, 011 | PASS |
| Cache/sessão/filas | config/cache, queue, Compose | §§2, 7 | redis + lembretes | EV-HEAD-008, 009, 018 | PASS |
| Anexos | Flysystem e serviço | §§2, 6 | s3 externo + anexos | EV-HEAD-017 | PASS |
| Lembretes | scheduler, command, job, canais | §§2, 4, 6 | worker/scheduler + lembretes | EV-HEAD-018..020, 026 | PASS |
| Tenancy/segurança | middleware, scopes, casts | §§5, 8 | auth_tenancy/seguranca_dados | EV-HEAD-010, 014..016 | PASS |
| Eventos | event/listeners | §4 | eventos | EV-HEAD-022 | PASS |
| Observabilidade | Handler/Sentry/logging | §9 | observabilidade + Sentry | EV-HEAD-023 | PASS condicional |
| Operação/riscos | entrypoint, health, Compose | §§7, 10 | nginx/app/scheduler/worker | EV-HEAD-024, 028, 030 | PASS com limitações |
