# Matriz de continuidade C4 — Passo 21

| Elemento/relação | C4 N1 | C4 N2 | C4 N3 | Evidências | Resultado |
|---|---|---|---|---|---|
| Horalis | Sistema `horalis` | Fronteira `horalis` | Container `app` expandido | EV-HEAD-001, 002 | Consistente |
| Usuário da clínica | `ator_clinica` → Horalis | → `nginx` | → `entrada` | EV-HEAD-013 | Consistente |
| Paciente | `ator_paciente` → Horalis | → `nginx` | → `entrada` | EV-HEAD-012, 014 | Consistente |
| Consumidor API | `consumidor_api` → Horalis | → `nginx` | → `entrada` | EV-HEAD-029 | Consistente |
| WhatsApp/Twilio | Horalis → provedores | `worker` → provedores | `lembretes` → provedores | EV-HEAD-019, 020 | Consistente |
| S3 | Horalis → S3 externo | `app` → `s3` externo | `anexos` → `s3` externo | EV-HEAD-017 | Corrigido e consistente |
| Sentry | Horalis → Sentry | `app` → Sentry | `observabilidade` → Sentry | EV-HEAD-023 | Consistente/condicional |
| Nginx → app | Implícito no sistema | `nginx` → `app` FastCGI | `nginx` → `entrada` | EV-HEAD-004, 005 | Consistente |
| app → PostgreSQL/Redis | Implícito no sistema | Relações de runtime | `persistencia`/`lembretes` → armazenamentos | EV-HEAD-007..009 | Consistente |
| Scheduler/worker | Não expostos | Containers distintos, mesma imagem | Externos ao `app`; invocam `operacao`/`lembretes` | EV-HEAD-006, 018, 028 | Consistente |
