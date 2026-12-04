# Matriz de evidências da arquitetura atual no HEAD

Referência fixa: `HEAD_COMMIT=89ba715711ffdee5c84a49b252d315845ce307cb`.

| ID | Perspectiva | Afirmação verificável | Fonte no HEAD | Situação |
|---|---|---|---|---|
| EV-HEAD-001 | Estrutura | Aplicação Laravel/PHP com diretórios app, config, routes, database, tests e resources | `composer.json`, árvore Git | Confirmada |
| EV-HEAD-002 | Stack | PHP 8.2 e Laravel 10.10, resolvidos em Laravel 10.50.3 | `composer.json`, `composer.lock` | Confirmada |
| EV-HEAD-003 | Dependências | Sanctum, Guzzle, Flysystem S3, Predis e Sentry estão declarados e resolvidos | `composer.json`, `composer.lock` | Confirmada |
| EV-HEAD-004 | Execução | Nginx encaminha PHP para `app:9000` e serve `public` | `docker/nginx/default.conf` | Confirmada |
| EV-HEAD-005 | Execução | Dockerfile usa PHP-FPM 8.2, extensões PostgreSQL/zip/pcntl/bcmath e Composer | `docker/Dockerfile` | Confirmada |
| EV-HEAD-006 | Containers | Compose declara nginx, app, worker, scheduler, postgres, redis e s3 | `docker-compose.yml` | Confirmada |
| EV-HEAD-007 | Banco | PostgreSQL é conexão padrão e serviço Compose | `config/database.php`, `.env.example`, Compose | Confirmada |
| EV-HEAD-008 | Cache/sessão | Redis é driver de cache e sessão no ambiente de referência | `config/cache.php`, `config/session.php`, `.env.example` | Confirmada |
| EV-HEAD-009 | Filas | Redis é conexão padrão e worker consome `notificacoes,default` | `config/queue.php`, Compose | Confirmada |
| EV-HEAD-010 | Tenancy | Middleware identifica tenant pelo usuário e TenantScope filtra modelos | `IdentificarTenant.php`, `TenantScope.php`, `BelongsToTenant.php` | Confirmada |
| EV-HEAD-011 | Persistência | Modelos clínicos usam `tenant_id` e relações Eloquent | `app/Models`, migrations | Confirmada |
| EV-HEAD-012 | API | API v1 expõe token, horários e agendamentos | `routes/api.php`, controllers API | Confirmada |
| EV-HEAD-013 | Web | Painel web usa sessão, CSRF, auth e middleware tenant | `routes/web.php`, `Http/Kernel.php` | Confirmada |
| EV-HEAD-014 | Auth | Paciente emite token Sanctum; usuários web usam guard de sessão | `AuthController.php`, `config/auth.php`, migrations | Confirmada |
| EV-HEAD-015 | Autorização | O papel do usuário existe, mas não há middleware/policy de papel aplicado nas rotas | `User.php`, rotas, busca por `papel`/`Policy` | Limitação confirmada |
| EV-HEAD-016 | Segurança | CPF/notas são encrypted; CPF possui HMAC para busca; senhas usam cast hashed | `Paciente.php`, `Agendamento.php`, `HashCpf.php` | Confirmada |
| EV-HEAD-017 | Anexos | Anexos usam disco S3, caminho inclui tenant/agendamento e URL temporária de 10 min | `ArmazenamentoAnexos.php`, `config/filesystems.php` | Confirmada |
| EV-HEAD-018 | Lembretes | Scheduler enfileira lembretes; job aplica retries/backoff e marca envio | `Console/Kernel.php`, commands, job | Confirmada |
| EV-HEAD-019 | Canais | Fábrica monta WhatsApp + SMS e fallback sequencial | `FabricaDeCanais.php`, canais, fallback | Confirmada |
| EV-HEAD-020 | Integrações | WhatsApp Cloud Graph API e Twilio são chamados por HTTP | `WhatsAppCloud.php`, `SmsTwilio.php` | Confirmada |
| EV-HEAD-021 | Domínio | Disponibilidade calcula faixas, conflitos, bloqueios e feriados | `Agenda/Disponibilidade.php` | Confirmada |
| EV-HEAD-022 | Eventos | Mudança de status dispara listeners de log e lista de espera | EventServiceProvider, evento/listeners | Confirmada |
| EV-HEAD-023 | Observabilidade | Logs são configuráveis; Sentry está integrado no handler/config, DSN é opcional | `Handler.php`, `config/sentry.php`, `.env.example` | Confirmada/condicional |
| EV-HEAD-024 | Prontidão | Entrypoint aguarda Postgres, roda migrate/seed e cria marcador health | `docker/entrypoint.sh`, Compose | Confirmada; execução produtiva desconhecida |
| EV-HEAD-025 | Testes | Existem 22 arquivos de teste cobrindo API, tenancy, filas, criptografia, anexos e domínio | `tests/` | Confirmada |
| EV-HEAD-026 | Resiliência | Queue job possui 3 tentativas, timeout 30s e backoff 30/120/300; canais têm fallback | Job, `CanalComFallback.php` | Confirmada |
| EV-HEAD-027 | Concorrência | Criação de agendamento usa transação e lock do profissional | API `AgendamentoController.php` | Confirmada |
| EV-HEAD-028 | Escalabilidade | Compose separa web/app, worker e scheduler; não comprova autoscaling ou produção | Compose, configurações | Parcial; limitação |
| EV-HEAD-029 | Externos | Consumidor de API/mobile é externo ao repositório; implementação interna não está presente | `routes/api.php`, estrutura Git | Confirmada como fronteira |
| EV-HEAD-030 | Configuração | Drivers de WhatsApp/SMS default são `log` no `.env.example` | `.env.example`, `config/lembretes.php` | Confirmada; vigência externa desconhecida |

As evidências são observações do código/configuração no HEAD, não prova de implantação produtiva ou execução de infraestrutura externa.
