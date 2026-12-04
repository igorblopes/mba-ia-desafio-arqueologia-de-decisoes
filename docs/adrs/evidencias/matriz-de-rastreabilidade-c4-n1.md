# Matriz de rastreabilidade C4 Nível 1

| ID | Elemento/relação | Fonte primária | Evidência HEAD | HLD/ADR | Situação |
|---|---|---|---|---|---|
| C4-001 | Horalis como sistema de agendamento | Rotas, controllers, composer | EV-HEAD-001/012/013 | HLD §1; ADR-001/005/012 | Confirmado |
| C4-002 | Usuário da clínica → Horalis | `routes/web.php`, auth, middleware tenant | EV-HEAD-013/015 | HLD §§1/6/8 | Confirmado |
| C4-003 | Paciente → Horalis | `routes/api.php`, `AuthController`, Sanctum | EV-HEAD-012/014 | HLD §§1/6/8; ADR-005/006 | Confirmado |
| C4-004 | Consumidor externo → Horalis | API v1 e ausência de cliente no repositório | EV-HEAD-012/029 | HLD §§1/6 | Limite explícito |
| C4-005 | Horalis → WhatsApp Cloud | `WhatsAppCloud.php`, config | EV-HEAD-019/020/030 | HLD §§2/6; ADR-011 | Confirmado no código; uso externo desconhecido |
| C4-006 | Horalis → Twilio SMS | `SmsTwilio.php`, config | EV-HEAD-019/020/030 | HLD §§2/6; ADR-011 | Confirmado no código; uso externo desconhecido |
| C4-007 | Horalis → S3 | `ArmazenamentoAnexos.php`, filesystem | EV-HEAD-017 | HLD §§2/5/6; ADR-008 | Confirmado/configurável |
| C4-008 | Horalis → Sentry | `Handler.php`, `config/sentry.php` | EV-HEAD-023 | HLD §§2/9; ADR-007 | Condicional |

Todos os elementos são de contexto; controllers, models, jobs, worker, scheduler, PostgreSQL, Redis, Nginx e S3Mock não foram expostos como elementos internos neste nível.
