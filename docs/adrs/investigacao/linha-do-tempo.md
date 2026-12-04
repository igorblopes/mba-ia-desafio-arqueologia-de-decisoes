# Linha do tempo documental preliminar

| Evento ID | Data | Evento | Fonte | Evidências | Candidato | Situação |
|---|---|---|---|---|---|---|
| EVT-001 | 2019-04-02 | MVP, monólito Laravel/Blade e schema por clínica definidos | SRC-003 | EV-ATA-001/002 | DEC-CAND-001/002 | Confirmar Git |
| EVT-002 | 2019-06-03 | Lembretes síncronos por e-mail no cron relatados | SRC-006 | EV-SLACK-001 | DEC-CAND-003 | Confirmar Git |
| EVT-003 | 2020-02-12 | Redis, worker dedicado, enfileiramento e lock escolhidos após duplicidade | SRC-006 | EV-SLACK-003/004 | DEC-CAND-003 | Confirmar Git |
| EVT-004 | 2020-03-10 | CanalLembrete, SMS Twilio e abstração de canal definidos | SRC-006 | EV-SLACK-005/006 | DEC-CAND-004 | Confirmar Git |
| EVT-005 | 2021-02-17 | API REST /api/v1 e Sanctum escolhidos no monólito | SRC-006 | EV-SLACK-007/008 | DEC-CAND-005/006 | Confirmar Git |
| EVT-006 | 2021-06-07 | Migração VPS para AWS relatada como concluída | SRC-006 | EV-SLACK-009 | DEC-CAND-007 | Confirmar Git |
| EVT-007 | 2021-08-10/19 | S3 para anexos e Redis para sessões após problema com duas instâncias | SRC-006 | EV-SLACK-010/011 | DEC-CAND-008 | Confirmar Git |
| EVT-008 | 2022-04-12 | Deploy com migration sequencial causa estado misto e erros | SRC-008 | EV-PM-001/002 | DEC-CAND-009 | Confirmar Git |
| EVT-009 | 2022-05-03/20 | Criptografia precede escolha de schema único/tenant_id | SRC-004/005 | EV-EMAIL-001/002, EV-ATA-003/004 | DEC-CAND-009/010 | Confirmar Git |
| EVT-010 | 2022-06-27 | Janela de sábado e contagens corretas relatadas | SRC-006 | EV-SLACK-012 | DEC-CAND-009 | Confirmar Git |
| EVT-011 | 2023-05-09/06-06 | Meilisearch/Scout experimentado e revertido | SRC-007 | EV-SLACK-013/014 | DEC-CAND-011 | Avaliar 3 Es |
| EVT-012 | 2023-09-12 | WhatsApp principal, SMS fallback e opt-in comunicados | SRC-007 | EV-SLACK-015/016 | DEC-CAND-012 | Confirmar Git |
| EVT-013 | 2024-03-12/13 | Timeout/tries/backoff ajustados após SMS instável | SRC-006 | EV-SLACK-017 | DEC-CAND-013 | Avaliar 3 Es |
| EVT-014 | 2025-03-11 | Compose aguarda banco e roda migrate/seed | SRC-006 | EV-SLACK-018 | DEC-CAND-014 | Avaliar 3 Es |

Linha exclusivamente documental; não consolida cronologia Git nem vigência atual.
