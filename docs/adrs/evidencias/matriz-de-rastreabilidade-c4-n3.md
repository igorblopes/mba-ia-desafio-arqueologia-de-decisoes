# Matriz de rastreabilidade — C4 Nível 3

| ID | Elemento/relacionamento | Código/arquivo no HEAD | Evidências | Resultado |
|---|---|---|---|---|
| C4-3-001 | `entrada` | `routes/web.php`, `routes/api.php`, controllers, views/resources | EV-HEAD-012, 013 | Confirmado |
| C4-3-002 | `auth_tenancy` | `IdentificarTenant.php`, `TenantContext.php`, `TenantScope.php`, Sanctum | EV-HEAD-010, 014, 015 | Confirmado |
| C4-3-003 | `agenda` | `Agenda/Disponibilidade.php`, controllers de agendamento | EV-HEAD-021, 027 | Confirmado |
| C4-3-004 | `persistencia` | `app/Models`, migrations | EV-HEAD-007, 011 | Confirmado |
| C4-3-005 | `lembretes` | Commands, Job, `app/Lembretes`, Kernel | EV-HEAD-018, 019, 020, 026 | Confirmado |
| C4-3-006 | `anexos` | `ArmazenamentoAnexos.php`, `Anexo.php`, controller | EV-HEAD-017 | Confirmado |
| C4-3-007 | `seguranca_dados` | casts, `HashCpf.php`, `Cpf.php` | EV-HEAD-016 | Confirmado |
| C4-3-008 | `eventos` | Event, listeners, EventServiceProvider | EV-HEAD-022 | Confirmado |
| C4-3-009 | `operacao` | Console Kernel, Commands, health route | EV-HEAD-018, 024 | Confirmado |
| C4-3-010 | `observabilidade` | Handler, configuração Sentry e logging | EV-HEAD-023 | Confirmado/condicional |
| C4-3-011 | Atores/consumidor → `entrada` | Rotas web/API e Nginx do C2 | EV-HEAD-004, 012, 013, 029 | Confirmado |
| C4-3-012 | `entrada` → auth/agenda/persistência/anexos | Controllers e middleware | EV-HEAD-010, 012, 013, 017, 021 | Confirmado |
| C4-3-013 | auth/agenda/anexos/eventos → persistência | Models, scopes, transações e listeners | EV-HEAD-007, 010, 011, 021, 022, 027 | Confirmado |
| C4-3-014 | persistência → PostgreSQL | Configuração PDO e migrations | EV-HEAD-007, 011 | Confirmado |
| C4-3-015 | anexos → S3 | `ArmazenamentoAnexos`, Flysystem config | EV-HEAD-017 | Confirmado |
| C4-3-016 | scheduler/operacao → lembretes | Kernel, command de enfileiramento | EV-HEAD-018 | Confirmado |
| C4-3-017 | worker → lembretes | Job e queue binding | EV-HEAD-009, 018, 026 | Confirmado |
| C4-3-018 | lembretes → Redis | Cache deduplication e queue driver | EV-HEAD-008, 009, 018 | Confirmado |
| C4-3-019 | lembretes → WhatsApp/Twilio | Canais, fábrica e fallback | EV-HEAD-019, 020, 026, 030 | Confirmado no código/configuração |
| C4-3-020 | componentes → observabilidade/Sentry | Handler, logs e integração condicional | EV-HEAD-023 | Confirmado/condicional |

As relações agrupadas acima correspondem às 26 declarações `Rel` do arquivo PlantUML; o agrupamento documental evita transformar cada chamada de método em uma relação arquitetural independente.
