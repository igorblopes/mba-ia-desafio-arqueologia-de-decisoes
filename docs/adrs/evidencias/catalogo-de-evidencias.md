# Catálogo consolidado de evidências

Versão consultada: BASE_COMMIT 683762ff17c93179b597bb06c703a80d82d82d06. Os trechos completos permanecem nas fontes.

| ID | Tipo | Data | Fonte/localização | Descrição | Candidatos | Situação |
|---|---|---|---|---|---|---|
| EV-DOC-001 | DOC | 2026-10-02 | contexto/LEIA-ME.md:5-18 | Material incompleto; conversas ausentes; export sem anexos/reações/assinaturas; fonte não é verdade absoluta | Todos | Verificada |
| EV-DOC-002 | DOC | jul/2019 | docs/ARQUITETURA.md:9-19 | Monólito Laravel/Blade, Postgres, cron, disco local e SMTP descritos | 001/003/008 | Verificada |
| EV-DOC-003 | DOC | jul/2019 | docs/ARQUITETURA.md:23-37 | Schema por clínica, search_path, migrations e criação de tenant descritos | 002 | Verificada |
| EV-ATA-001 | ATA | 2019-04-02 | ata kickoff:20-43 | Monólito Laravel/Blade escolhido sobre Node/React por prazo, experiência e simplicidade | 001 | Verificada |
| EV-ATA-002 | ATA | 2019-04-02 | ata kickoff:53-62 | Schema por clínica escolhido por isolamento de dados sensíveis; coluna clinica_id descartada | 002 | Verificada |
| EV-ATA-003 | ATA | 2022-05-20 | ata tenancy:12-19 | 380 schemas, crescimento de tempo e estado misto motivam reavaliação | 009 | Verificada |
| EV-ATA-004 | ATA | 2022-05-20 | ata tenancy:46-72 | tenant_id/escopo global escolhido; riscos e pré-condição de criptografia registrados | 009/010 | Verificada |
| EV-SLACK-001 | SLACK | 2019-06-03 | arquitetura:7-8 | Lembrete síncrono no cron a cada 10 minutos | 003 | Verificada |
| EV-SLACK-002 | SLACK | 2019-07-01 | arquitetura:9-10 | MVP no ar para três parceiras | 001 | Verificada |
| EV-SLACK-003 | SLACK | 2020-02-11/12 | arquitetura:12-31 | Duplicidade/lentidão; database e SQS avaliados; Redis/worker escolhidos | 003 | Verificada |
| EV-SLACK-004 | SLACK | 2020-02-12/17 | arquitetura:31-44 | Enfileiramento, job, fila e lock implementados/relatados como no ar | 003 | Confirmar Git |
| EV-SLACK-005 | SLACK | 2020-03-10 | arquitetura:46-61 | SMS/Twilio e interface CanalLembrete com e-mail como implementação | 004 | Verificada |
| EV-SLACK-006 | SLACK | 2020-03-16 | arquitetura:62-65 | SMS em produção nas parceiras é relatado | 004 | Confirmar Git |
| EV-SLACK-007 | SLACK | 2021-02-17 | arquitetura:80-87 | API no monólito, REST e /api/v1 escolhidos | 005 | Verificada |
| EV-SLACK-008 | SLACK | 2021-02-17/24 | arquitetura:88-100 | JWT considerado; Sanctum escolhido; API v1 em produção | 006 | Verificada |
| EV-SLACK-009 | SLACK | 2021-06-07 | arquitetura:103-107 | Migração VPS para AWS relatada | 007 | Confirmar Git |
| EV-SLACK-010 | SLACK | 2021-08-10 | arquitetura:113-120 | Disco local/sessão em arquivo falham com duas instâncias | 008 | Verificada |
| EV-SLACK-011 | SLACK | 2021-08-10/19 | arquitetura:121-134 | S3, URL temporária, Redis, migração de 41 mil arquivos e remoção local | 008 | Confirmar Git |
| EV-SLACK-012 | SLACK | 2022-06-27 | arquitetura:145-148 | Log por schema e janela de sábado com contagens corretas relatados | 009 | Confirmar Git |
| EV-SLACK-013 | SLACK | 2023-05-09/18 | geral:65-75 | Scout/Meilisearch testados; índice ficou desatualizado | 011 | Verificada |
| EV-SLACK-014 | SLACK | 2023-06-06/07 | geral:76-81 | Teste não compensou; três reverts e container desligado | 011 | Verificada |
| EV-SLACK-015 | SLACK | 2023-09-12 | geral:85-92 | WhatsApp principal, SMS fallback, opt-in e cadeia CanalLembrete | 012 | Verificada |
| EV-SLACK-016 | SLACK | 2023-09-12 | geral:93-100 | Custo/leitura do SMS; BSPs avaliados; Cloud API direta escolhida | 012 | Verificada |
| EV-SLACK-017 | SLACK | 2024-03-12/13 | arquitetura:162-169 | Timeout/tries/backoff ajustados após SMS repetido | 013 | Verificada |
| EV-SLACK-018 | SLACK | 2025-03-11 | arquitetura:177-178 | Compose aguarda Postgres e roda migrate/seed | 014 | Verificada |
| EV-SLACK-019 | SLACK | 2023-10-17 | geral:103-105 | Helena associa unificação à economia de RDS; Thiago confirma queda de custo | 009 | Verificada; retrospectiva |
| EV-EMAIL-001 | EMAIL | 2022-05-03 | email:14-32 | DPO recomenda criptografia de CPF/notas, hash e testes/restrição de acesso | 010 | Verificada |
| EV-EMAIL-002 | EMAIL | 2022-05-04 | email:44-65 | Rafael aceita criptografia antes da unificação e leva à reunião | 009/010 | Verificada |
| EV-PM-001 | PM | 2022-04-14 | postmortem:11-23 | Migration em 380 schemas, código antes da migration, estado misto e impacto | 009 | Verificada |
| EV-PM-002 | PM | 2022-04-14 | postmortem:25-61 | Infra, timeline e três causas raiz documentadas | 009 | Verificada |
| EV-PM-003 | PM | 2022-04-14 | postmortem:63-87 | Ações, falhas e avaliação de multi-tenancy registrada | 009 | Verificada |
| EV-GIT-001 | GIT | 2019-04-01 | 92b00f0e34422d1bbdec3530c7f7677bfaa929cc; package.json/resources | Frontend do skeleton removido para Blade puro | 001 | Hash/path verificados |
| EV-GIT-002 | GIT | 2019-05-08 | 7a4da6ad5a62eb8a38caf923518d32ca734cfd84; app/Http/Kernel.php; database/migrations/tenant/ | Schema por clínica, search_path e migrations tenant | 002 | Hash/path verificados |
| EV-GIT-003 | GIT | 2019-05-10 | 797ec444b306458bb6173a1cbd97143ba98c6a5b; app/Console/Commands/TenantsMigrate.php | Comando tenants:migrate introduzido | 002 | Hash/path verificados |
| EV-GIT-004 | GIT | 2020-02-12 | e4cf1d529e4d30ee85d420fffeab644f8dae13a1; docker-compose.yml | Redis, worker e supervisor adicionados ao ambiente | 003 | Hash/path verificados |
| EV-GIT-005 | GIT | 2020-02-17 | d79772dcc23b7b2158cfb6e051cba7285b812311; app/Console/Commands/EnfileirarLembretes.php | Comando síncrono substituído por enfileiramento | 003 | Hash/path verificados |
| EV-GIT-006 | GIT | 2020-02-27 | 8142e75d0b2ee1555c2af49408d22b04ab9c85ae; app/ | Lock para evitar duplicidade na fila | 003 | Hash/path verificados |
| EV-GIT-007 | GIT | 2020-03-10 | 850b301b9730bc3157ab30506e9cbb5809d42bc2; app/Lembretes/CanalLembrete.php | Interface de canal e implementação de e-mail | 004 | Hash/path verificados |
| EV-GIT-008 | GIT | 2021-03-02 | 4381c6bdf5612e4cd1f7d14a301e9133456816bc; composer.json; config/sanctum.php; routes/api.php | Sanctum e estrutura da API introduzidos | 005/006 | Hash/path verificados |
| EV-GIT-009 | GIT | 2021-03-04 | e75f6080ff8b83a1ecdb9754a02260f4eaa3c467; app/Http/Controllers/Api/V1/AuthController.php | Login de paciente por token | 006 | Hash/path verificados |
| EV-GIT-010 | GIT | 2021-05/06 | 69b2887b6af87ae28086a233c1d35914f7a477fa; d93c79ba68e899bda630e253308c6f2448b2a726; 3f8c39d61acd6ac387c10c0d28264dcbf4065c29 | Load balancer, scheduler próprio e health check | 007/015 | Hash/path verificados |
| EV-GIT-011 | GIT | 2021-08-10 | 72295a38d27795c98bbb8ef6b4d4945ca217c90e; docker-compose.yml | S3 e serviço local no compose | 008 | Hash/path verificados |
| EV-GIT-012 | GIT | 2021-08-11/12/17 | 1eec607b7224b31120340e53d9a06d750b6213fa; 220dd2ef651ee0203c975ffa143af1b53adb5748; 4e96d46f731cf5273a2774d0e6f9f52b987d6af6 | Anexos S3, migração e sessões Redis | 008 | Hash/path verificados |
| EV-GIT-013 | GIT | 2022-05-10/17 | 1be1d2263713a962e87f4fadc2d13e584cc94b6c; 1896d92d18c9b63f4c8b6fec23fa66b33cc26f59 | Criptografia e comando para dados existentes | 009/010 | Hash/path verificados |
| EV-GIT-014 | GIT | 2022-06-07/09 | 396964c118618412a1348f5e32f91c7936a3d59d; 08fab1a32bdad056719035be7f9ff32346cc3092 | Escopo global, tenant context e tenant_id | 009 | Hash/path verificados |
| EV-GIT-015 | GIT | 2022-06-28 | 827b1b71a4f067c7df7db0d2d6683b90d9a07422; app/Http/Middleware/IdentificarTenantPorCabecalho.php | Remoção do schema por clínica e comandos associados | 002/009 | Hash/path verificados |
| EV-GIT-016 | GIT | 2023-05-16/18 | a08461fc0cb50af41cc54b34c174871369376799; 8629f57bfac93805951caaa655e00a959f5058b8 | Scout/Meilisearch e indexação | 011 | Hash/path verificados |
| EV-GIT-017 | GIT | 2023-06-06 | a9de541185860b5e164fdb14b2c329185673d6e7; 307e5646c83b09b9c5473f5ad69b03268945080b; c99efbbac1a1724a64b197d73d141070b8cf849b | Três reverts do experimento | 011 | Hash/path verificados |
| EV-GIT-018 | GIT | 2023-09-05/06 | 174d1ba2171ab50deb1b0486cb7c47b5e2623919; e1dc55ffc4ed867224f84cf2c1d29d423871706f | WhatsApp Cloud e opt-in | 012 | Hash/path verificados |
| EV-GIT-019 | GIT | 2023-09-12 | 16d93d2f5ca9cd398f70e06a17c8811a35c29fab; app/Lembretes/CanalComFallback.php | WhatsApp principal, fallback e fábrica de canais | 012 | Hash/path verificados |
| EV-GIT-020 | GIT | 2025-01/02 | e3b22522a2d372e212768e44a73b79c11eb419ce; 8cd4f7d229c8e4a459e66ae8e84114a991e2b167; app/Agenda/Disponibilidade.php | Serviço de disponibilidade e adoção pela API | 016 | Hash/path verificados |
| EV-GIT-021 | GIT | 2025-03-11 | eff7ee971f61ade7cfebc6ad26f8ee13b0c648b4; docker/entrypoint.sh; docker/aguardar-banco.php | Entrypoint aguarda Postgres e executa migrations | 014 | Hash/path verificados |
| EV-COD-001 | CÓDIGO | 2019-04-01 | `92b00f0`; package.json, resources/js, resources/sass, webpack.mix.js | Frontend do skeleton removido | 001 | Verificada |
| EV-COD-002 | CÓDIGO | BASE | `683762f`; resources/views, public/css/painel.css | Views Blade permanecem e artefatos removidos não estão no estado final | 001 | Verificada |
| EV-COD-003 | CÓDIGO | 2019-05-08 | `7a4da6a`; DefinirSchemaTenant, GerenciadorSchemas, database/migrations/tenant | Middleware e search_path por tenant | 002 | Verificada |
| EV-COD-004 | CÓDIGO | 2019-05-10 | `797ec44`; TenantsMigrate.php | Migração de schemas por tenant | 002 | Verificada |
| EV-COD-005 | CÓDIGO | 2022-06-28 | `827b1b7`; remoções e IdentificarTenantPorCabecalho | Substituição do caminho de schema | 002/009 | Verificada |
| EV-COD-006 | CÓDIGO | 2020-02-12 | `e4cf1d5`; docker-compose.yml, Dockerfile, Supervisor | Redis/worker configurados | 003 | Verificada |
| EV-COD-007 | CÓDIGO | 2020-02-17 | `d79772d`; EnfileirarLembretes.php, EnviarLembretes.php, Kernel, teste | Comando síncrono substituído por dispatch | 003 | Verificada |
| EV-COD-008 | CÓDIGO | 2020-02-27 | `8142e75`; EnfileirarLembretes.php | Cache::add por lembrete antes do dispatch | 003 | Verificada |
| EV-COD-009 | CÓDIGO | 2020-03-10 | `850b301`; CanalLembrete, EmailCanal, Job, provider | Contrato de canal introduzido | 004 | Verificada |
| EV-COD-010 | CÓDIGO | 2023-09-12 | `16d93d2`; FabricaDeCanais, CanalComFallback | Seleção configurável e fallback | 004/012 | Verificada |
| EV-COD-011 | CÓDIGO | 2021-03-02 | `4381c6b`; composer, sanctum, migration, routes | Sanctum instalado e API v1 iniciada | 005/006 | Verificada |
| EV-COD-012 | CÓDIGO | 2021-03-04 | `e75f608`; AuthController, Paciente, routes | Login por token implementado | 006 | Verificada |
| EV-COD-013 | CÓDIGO | BASE | `683762f`; routes/api.php | Rotas v1 protegidas por Sanctum/tenant | 005/006 | Verificada |
| EV-COD-014 | CÓDIGO | 2021-05-11 | `69b2887`; TrustProxies | Aplicação atrás de proxy confiável | 007/015 | Verificada |
| EV-COD-015 | CÓDIGO | 2021-06-15 | `d93c79b`; docker-compose.yml | Scheduler em serviço próprio | 015 | Verificada |
| EV-COD-016 | CÓDIGO | 2021-06-22 | `3f8c39d`; routes/web.php, HealthTest | Health check e teste | 015 | Verificada |
| EV-COD-017 | CÓDIGO | 2021-08-10 | `72295a3`; composer, Compose, filesystems | S3 declarado/configurado e serviço local | 008 | Verificada |
| EV-COD-018 | CÓDIGO | 2021-08-11 | `1eec607`; ArmazenamentoAnexos, controller, config | Anexos em S3 e URL temporária | 008 | Verificada |
| EV-COD-019 | CÓDIGO | 2021-08-12 | `220dd2e`; MigrarAnexosParaS3.php | Migração de anexos locais | 008 | Verificada |
| EV-COD-020 | CÓDIGO | 2021-08-17 | `4e96d46`; config/cache.php, session.php | Sessões/cache em Redis | 008 | Verificada |
| EV-COD-021 | CÓDIGO | 2022-05-10 | `1be1d22`; Paciente, Agendamento, migration | CPF/notas com criptografia de campo | 010 | Verificada |
| EV-COD-022 | CÓDIGO | 2022-05-12 | `98ff77d`; HashCpf, PacienteController, migration | HMAC de CPF para busca | 010 | Verificada |
| EV-COD-023 | CÓDIGO | 2022-05-17 | `1896d92`; CriptografarDadosPacientes.php | Conversão idempotente por tentativa de decrypt | 010 | Verificada |
| EV-COD-024 | CÓDIGO | 2022-06-07 | `396964c`; TenantContext, TenantScope, BelongsToTenant | Escopo global e herança de tenant | 009 | Verificada |
| EV-COD-025 | CÓDIGO | 2022-06-09 | `08fab1a`; migration tenant_id | Tabelas clínicas passam ao public com tenant_id | 009 | Verificada |
| EV-COD-026 | CÓDIGO | 2022-06-14 | `f60eb60`; UnificarSchemas.php | Cópia, remapeamento de chaves e aviso sobre tokens | 009 | Verificada |
| EV-COD-027 | CÓDIGO | 2022-06-21 | `f61f605`; IsolamentoEntreClinicasTest.php | Testes de isolamento e herança | 009 | Verificada |
| EV-COD-028 | CÓDIGO | 2022-06-28 | `827b1b7`; middleware, models, commands, migration | Remoção do mecanismo por schema | 002/009 | Verificada |
| EV-COD-029 | CÓDIGO | 2023-05-16 | `a08461f`; Paciente, composer, config/scout.php | Scout/Searchable introduzidos | 011 | Verificada |
| EV-COD-030 | CÓDIGO | 2023-05-18 | `8629f57`; PacienteController | Busca Scout com filtro tenant | 011 | Verificada |
| EV-COD-031 | CÓDIGO | 2023-06-06 | `a9de541`, `307e564`, `c99efbb` | Três reversões removem experimento | 011 | Verificada |
| EV-COD-032 | CÓDIGO | 2023-09-05 | `174d1ba`; WhatsAppCloud, config | Cliente Cloud API com timeout | 012 | Verificada |
| EV-COD-033 | CÓDIGO | 2023-09-06 | `e1dc55f`; migration, Paciente, controllers, views, teste | Opt-in persistido e exposto | 012 | Verificada |
| EV-COD-034 | CÓDIGO | 2023-09-12 | `16d93d2`; fábrica, fallback, canais | Fallback WhatsApp/SMS configurável | 012 | Verificada |
| EV-COD-035 | CÓDIGO | 2025-01-21 | `e3b2252`; app/Agenda/Disponibilidade.php | Regras de disponibilidade centralizadas | 016 | Verificada |
| EV-COD-036 | CÓDIGO | 2025-02-18 | `8cd4f7d`; HorarioController, AgendamentoController, teste | API adota serviço de disponibilidade | 016 | Verificada |
| EV-COD-037 | CÓDIGO | 2025-03-11 | `eff7ee9`; entrypoint, aguardar-banco.php | Espera de Postgres, migrate e seed | 014 | Verificada |
| EV-COD-038 | CÓDIGO | BASE | `683762f`; docker-compose.yml | Marker de prontidão e dependências por healthcheck | 014 | Verificada |

## Normalização do Passo 8

| Categoria | Quantidade |
|---|---:|
| EV-DOC | 3 |
| EV-ATA | 4 |
| EV-SLACK | 19 |
| EV-EMAIL | 2 |
| EV-PM | 3 |
| EV-GIT | 21 |
| EV-COD | 38 |
| **Total** | **90** |

Todos os identificadores são únicos no catálogo. A validade referencial de hashes e caminhos Git foi verificada; a suficiência semântica é avaliada na [matriz consolidada](matriz-consolidada-de-evidencias.md) e nas fichas por candidata.

Validação do Passo 13: 29 hashes, 37 caminhos históricos e 15 referências documentais citados nas ADRs foram conferidos; não houve referência inválida.

## Evidências da arquitetura atual no HEAD — Passo 15

| Faixa | Quantidade | Escopo |
|---|---:|---|
| EV-HEAD-001..030 | 30 | Estrutura, stack, fronteiras, containers, componentes, fluxos, segurança, operação e correlação com ADRs |
| **Total catalogado** | **120** | 90 evidências históricas + 30 evidências do HEAD |

As evidências `EV-HEAD-*` referem-se ao `HEAD_COMMIT` fixado no relatório do Passo 15 e não alteram os IDs históricos anteriores.

## Rastreabilidade do HLD — Passo 16

O HLD utiliza as evidências `EV-HEAD-001..030` por meio da [matriz de rastreabilidade do HLD](matriz-de-rastreabilidade-do-hld.md). Não foram criados novos IDs de evidência; a redação do HLD não altera o catálogo histórico.

## Rastreabilidade do C4 Nível 1 — Passo 18

O C4 reutiliza as evidências `EV-HEAD-001..030` e não cria novos fatos primários. A decomposição de elementos e relações está na [matriz de rastreabilidade C4 N1](matriz-de-rastreabilidade-c4-n1.md); a validação remota de renderização é evidência de legibilidade/sintaxe do artefato, não de disponibilidade ou uso produtivo dos sistemas externos.

## Rastreabilidade do C4 Nível 2 — Passo 19

O C4 N2 também reutiliza `EV-HEAD-001..030`, sem fabricar novos fatos primários. Os 7 containers e 12 relações estão detalhados na [matriz de rastreabilidade C4 N2](matriz-de-rastreabilidade-c4-n2.md). A distinção entre Compose de referência e produção permanece explícita.

## Rastreabilidade do C4 Nível 3 — Passo 20

O C4 N3 reutiliza `EV-HEAD-001..030`, sem criar fatos primários novos. Os dez componentes, seus arquivos constituintes e suas dependências estão detalhados na [matriz de rastreabilidade C4 N3](matriz-de-rastreabilidade-c4-n3.md).

## Validação integrada — Passo 21

A auditoria integrada reutilizou as 30 evidências `EV-HEAD-*` e as matrizes de cada nível. A correção de fronteira do S3 é uma correção de representação, não uma nova evidência primária.

## Consolidação de rastreabilidade — Passo 22

Revisão global confirmou 120 identificadores únicos: 3 `EV-DOC`, 4 `EV-ATA`, 19 `EV-SLACK`, 2 `EV-EMAIL`, 3 `EV-PM`, 21 `EV-GIT`, 38 `EV-COD` e 30 `EV-HEAD`. Não foram renumeradas evidências nem criados IDs primários novos nesta etapa.
