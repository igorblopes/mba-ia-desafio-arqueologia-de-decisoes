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
