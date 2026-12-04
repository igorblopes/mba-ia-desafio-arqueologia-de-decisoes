# Catálogo de evidências documentais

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
