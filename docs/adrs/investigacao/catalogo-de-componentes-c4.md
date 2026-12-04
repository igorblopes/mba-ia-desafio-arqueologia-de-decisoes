# Catálogo de componentes C4 — Passo 20

## Referência e fronteira

- Container expandido: `app` / Aplicação web/API.
- Tecnologia: Laravel 10.50.3, PHP-FPM 8.2.
- `BASE_COMMIT`: `683762ff17c93179b597bb06c703a80d82d82d06`.
- `HEAD_COMMIT` arquitetural: `89ba715711ffdee5c84a49b252d315845ce307cb`.
- HEAD da elaboração: `3489fdb75ad687303eb4f6656315e1ae11fe6549`.

## Inventário consolidado

| ID | Componente | Alias | Tecnologia | Responsabilidade | Arquivos principais | Evidências |
|---|---|---|---|---|---|---|
| COMP-001 | Entrada web/API | `entrada` | Rotas, Controllers, Blade/Resources | Receber requisições, validar e produzir respostas | `routes/web.php`, `routes/api.php`, `app/Http/Controllers`, `app/Http/Resources`, `resources/views` | EV-HEAD-012, 013 |
| COMP-002 | Autenticação e tenancy | `auth_tenancy` | Middleware, Sanctum, Eloquent scopes | Autenticar e aplicar tenant/contexto | `IdentificarTenant.php`, `TenantContext.php`, `TenantScope.php`, `BelongsToTenant.php`, `AuthController.php` | EV-HEAD-010, 014, 015 |
| COMP-003 | Agenda e disponibilidade | `agenda` | PHP/Laravel e transações | Calcular horários, conflitos, bloqueios e agendamentos | `app/Agenda/Disponibilidade.php`, controllers de agenda/agendamento | EV-HEAD-021, 027 |
| COMP-004 | Persistência e domínio | `persistencia` | Eloquent, migrations, PostgreSQL | Entidades, relações, tenancy e persistência | `app/Models`, `database/migrations` | EV-HEAD-007, 011 |
| COMP-005 | Lembretes | `lembretes` | Commands, Jobs, Redis e HTTP clients | Enfileirar, executar, repetir e aplicar fallback | `EnfileirarLembretes.php`, `EnviarLembreteAgendamento.php`, `app/Lembretes`, `Console/Kernel.php` | EV-HEAD-018, 019, 020, 026 |
| COMP-006 | Anexos | `anexos` | Flysystem S3 | Armazenar arquivos e gerar URLs temporárias | `ArmazenamentoAnexos.php`, `Anexo.php`, `AnexoController.php` | EV-HEAD-017 |
| COMP-007 | Segurança de dados | `seguranca_dados` | Casts Laravel, HMAC-SHA-256 | Criptografar campos, hash de CPF e validar CPF | `Paciente.php`, `Agendamento.php`, `HashCpf.php`, `Cpf.php` | EV-HEAD-016 |
| COMP-008 | Eventos de domínio | `eventos` | Events/listeners Laravel | Registrar mudança de status e avisar lista de espera | `Agendamento.php`, `AgendamentoStatusAlterado.php`, listeners e provider | EV-HEAD-022 |
| COMP-009 | Operação | `operacao` | Artisan, scheduler e health check | Expor comandos, schedule e prontidão | `Console/Kernel.php`, `app/Console/Commands`, `routes/web.php` | EV-HEAD-018, 024 |
| COMP-010 | Observabilidade | `observabilidade` | Monolog/Handler/Sentry SDK | Registrar falhas e integrar Sentry condicionalmente | `app/Exceptions/Handler.php`, `config/sentry.php` | EV-HEAD-023 |

## Critério de agrupamento

Os componentes foram agrupados por capacidade arquitetural, pontos de entrada e dependências observáveis, não por diretório ou classe isolada. Controllers, models, jobs, listeners e commands são arquivos constituintes dos componentes; não são componentes individuais automaticamente.

## Elementos excluídos

| Elemento | Classificação | Justificativa | Evidências |
|---|---|---|---|
| Cada controller, model, migration ou view | Parte interna | Granularidade de classe/arquivo, não componente arquitetural independente | EV-HEAD-001, 011, 012, 013 |
| `EnviarLembreteAgendamento` isolado | Parte de Lembretes | Job executado pelo worker e compartilhado no código da aplicação | EV-HEAD-018, 026 |
| Worker e scheduler | Outros containers | Processos separados no C4 N2, apesar de compartilharem a imagem | EV-HEAD-006, 018, 028 |
| PostgreSQL, Redis e S3 | Outros containers | Armazenamentos fora do container expandido | EV-HEAD-006, 007, 008, 009, 017 |
| Sanctum, Flysystem, Guzzle, Predis, Sentry | Bibliotecas/dependências | Capacidades incorporadas aos componentes, não módulos autônomos | EV-HEAD-003 |
| Mobile/consumidor externo | Sistema externo | Não há implementação no repositório | EV-HEAD-029 |

## Continuidade para o Passo 21

O diagrama detalha apenas `app` e preserva os demais containers e integrações do C4 N2 como elementos externos. A validação integrada dos três níveis e do HLD fica reservada ao Passo 21.
