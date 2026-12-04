# Matriz de rastreabilidade documental

| ID | Afirmação | Classificação | Evidências | Candidato | Situação |
|---|---|---|---|---|---|
| AF-001 | Material exportado é incompleto e possui mensagens ausentes | Evidência direta | EV-DOC-001 | Todos | Verificada |
| AF-002 | Monólito Laravel/Blade foi escolhido por prazo, experiência e simplicidade | Evidência direta | EV-ATA-001 | 001 | Pendente de Git |
| AF-003 | Schema por clínica foi escolhido para isolamento de dados sensíveis | Evidência direta | EV-ATA-002/EV-DOC-003 | 002 | Pendente de Git |
| AF-004 | Redis/worker foram escolhidos após duplicidade e lentidão síncrona | Evidência direta | EV-SLACK-003/004 | 003 | Pendente de Git |
| AF-005 | CanalLembrete foi criado para abstrair e-mail, SMS e futuro WhatsApp | Evidência direta | EV-SLACK-005 | 004 | Pendente de Git |
| AF-006 | REST /api/v1 e Sanctum foram comunicados como adotados | Evidência direta | EV-SLACK-007/008 | 005/006 | Pendente de Git |
| AF-007 | S3/Redis foram adotados após falhas com duas instâncias | Evidência direta | EV-SLACK-010/011 | 008 | Pendente de Git |
| AF-008 | Postmortem atribui o incidente a migration sequencial, código antes da migration e horário comercial | Evidência direta | EV-PM-001/002 | 009 | Pendente de Git |
| AF-009 | DPO recomendou criptografia de campo, hash e conversão antes da unificação | Evidência direta | EV-EMAIL-001/002 | 010 | Pendente de Git |
| AF-010 | Ata de 20/05 registra escolha de schema único/tenant_id/escopo global | Evidência direta | EV-ATA-003/004 | 009 | Pendente de Git |
| AF-011 | Economia não foi motivo registrado na ata, mas apareceu como explicação retrospectiva no Slack | Divergência | EV-ATA-004, EV-SLACK-019 | 009 | DIV-001 |
| AF-012 | Meilisearch foi experimento revertido por manutenção e ganho pequeno | Evidência direta | EV-SLACK-013/014 | 011 | Pendente de Git |
| AF-013 | WhatsApp Cloud API foi comunicado como canal principal com fallback SMS | Evidência direta | EV-SLACK-015/016 | 012 | Pendente de Git |
| AF-014 | Ajustes de timeout/tries/backoff foram relatados após repetição de SMS | Evidência direta | EV-SLACK-017 | 013 | Pendente |
| AF-015 | Entrypoint de dev passou a aguardar Postgres e rodar migrate/seed | Evidência direta | EV-SLACK-018 | 014 | Pendente |
| AF-016 | Commit 7a4da6a altera Kernel/Provider/Tenancy e move migrations para tenant | Evidência direta de Git | EV-GIT-002 | 002 | Confirmar engenharia reversa |
| AF-017 | Enfileiramento foi implementado em sequência de Redis/worker, comando, job, failed jobs e lock | Evidência corroborada | EV-GIT-004/005/006, EV-SLACK-003/004 | 003 | Confirmar detalhes |
| AF-018 | Sanctum e login por token foram introduzidos em commits separados | Evidência direta de Git | EV-GIT-008/009 | 006 | Confirmar escopo |
| AF-019 | Anexos S3 e sessões Redis foram implementados por commits distintos após load balancer | Evidência corroborada | EV-GIT-010/011/012 | 008 | Confirmar comportamento |
| AF-020 | Criptografia/escopo global/tenant_id/remocao de schema formam sequência de 2022 | Evidência corroborada de Git | EV-GIT-013/014/015 | 009/010 | Confirmar migração |
| AF-021 | Meilisearch foi introduzido e revertido por três commits de revert | Evidência direta de Git | EV-GIT-016/017 | 011 | Avaliar 3 Es |
| AF-022 | WhatsApp Cloud, opt-in e fallback possuem commits distintos | Evidência direta de Git | EV-GIT-018/019 | 012 | Confirmar HEAD |
| AF-023 | Disponibilidade foi extraída para serviço e depois usada pela API | Evidência direta de Git | EV-GIT-020 | 016 | Engenharia reversa |
| AF-024 | Não há commits de merge na ancestralidade investigada | Evidência direta de Git | Inventário Git | Geral | Verificada |
