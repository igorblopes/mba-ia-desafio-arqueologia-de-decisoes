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

## Eventos do histórico Git

| Evento ID | Data | Natureza | Descrição | Hash | Evidências Git | Candidato | Situação |
|---|---|---|---|---|---|---|---|
| EVT-GIT-001 | 2019-04-01 | Inicialização | Projeto Laravel 5.8 e remoção do frontend do skeleton | c5c258b; 92b00f0 | EV-GIT-001/002 | DEC-CAND-001 | Preliminar |
| EVT-GIT-002 | 2019-05-08/10 | Introdução | Migrations de tenant, search_path e tenants:migrate | 7a4da6a; 797ec44 | EV-GIT-003/004 | DEC-CAND-002 | Preliminar |
| EVT-GIT-003 | 2020-02-12/27 | Evolução | Redis/worker, job, enfileiramento, failed jobs e prevenção de duplicidade | e4cf1d5; d79772d; 6252025; 8142e75 | EV-GIT-005/006 | DEC-CAND-003 | Preliminar |
| EVT-GIT-004 | 2020-03-10/16 | Evolução | CanalLembrete, Twilio e configuração por ambiente | 850b301; 8aad430; ecca671 | EV-GIT-007 | DEC-CAND-004 | Preliminar |
| EVT-GIT-005 | 2021-03-02/23 | Interface | Sanctum, login por token e endpoints API v1 | 4381c6b; e75f608; 4f09b9c | EV-GIT-008/009 | DEC-CAND-005/006 | Preliminar |
| EVT-GIT-006 | 2021-05/06 | Infraestrutura | Load balancer, scheduler próprio e health check | 69b2887; d93c79b; 3f8c39d | EV-GIT-010 | DEC-CAND-007 | Preliminar |
| EVT-GIT-007 | 2021-08 | Infraestrutura | S3, URLs temporárias, migração de anexos e Redis para sessões | 72295a3; 1eec607; 220dd2e; 4e96d46 | EV-GIT-011/012 | DEC-CAND-008 | Preliminar |
| EVT-GIT-008 | 2022-05/06 | Segurança/tenancy | Criptografia, hash, escopo global, tenant_id e remoção de schema | 1be1d22; 396964c; 08fab1a; 827b1b7 | EV-GIT-013/014/015 | DEC-CAND-009/010 | Preliminar |
| EVT-GIT-009 | 2023-05/06 | Experimento/reversão | Scout/Meilisearch introduzido e revertido em três commits | a08461f; 8629f57; a9de541; 307e564; c99efbb | EV-GIT-016/017 | DEC-CAND-011 | Preliminar |
| EVT-GIT-010 | 2023-09 | Integração | WhatsApp Cloud, opt-in, fallback e testes | 174d1ba; e1dc55f; 16d93d2; 0e38e8f | EV-GIT-018/019 | DEC-CAND-012 | Preliminar |
| EVT-GIT-011 | 2025-01/02 | Refatoração estrutural | Disponibilidade extraída para serviço e API passa a utilizá-lo | e3b2252; 8cd4f7d | EV-GIT-020 | DEC-CAND-016 | Preliminar |
| EVT-GIT-012 | 2025-03 | Infraestrutura | Entrypoint aguarda Postgres e executa migrations | eff7ee9 | EV-GIT-021 | DEC-CAND-014 | Preliminar |

## Eventos de implementação verificados no código

| Evento ID | Janela | Investigação | Estado anterior | Estado posterior | Evidências | Consequência demonstrável |
|---|---|---|---|---|---|---|
| EVT-COD-001 | 2019-05 a 2022-06 | INV-COD-002/009 | `search_path` por schema | `TenantContext` + `TenantScope` + `tenant_id` | EV-COD-003..005, EV-COD-024..028 | Mecanismo de isolamento substituído |
| EVT-COD-002 | 2020-02 | INV-COD-003 | Envio no comando | dispatch para Redis/worker com guards | EV-COD-006..008 | Processamento assíncrono implementado |
| EVT-COD-003 | 2020-03 a 2023-09 | INV-COD-004/011 | Canal acoplado/e-mail | contrato, fábrica, WhatsApp e fallback | EV-COD-009/010, EV-COD-032..034 | Seleção e fallback de canais implementados |
| EVT-COD-004 | 2021-03 | INV-COD-005 | Sem token API | Sanctum + `/api/v1/auth/token` | EV-COD-011..013 | Interface autenticada implementada |
| EVT-COD-005 | 2021-08 | INV-COD-007 | Disco/sessão locais | S3, URL temporária e Redis session | EV-COD-017..020 | Dependências de estado externo introduzidas |
| EVT-COD-006 | 2022-05/06 | INV-COD-008/009 | CPF consultável diretamente e schemas | CPF cifrado/hash + tabelas public com tenant | EV-COD-021..028 | Persistência e isolamento alterados |
| EVT-COD-007 | 2023-05/06 | INV-COD-010 | Busca relacional | experimento Scout/Meili | EV-COD-029..031 | Experimento removido do estado final |
| EVT-COD-008 | 2025-01/02 | INV-COD-012 | Cálculo nos controllers | serviço `Disponibilidade` | EV-COD-035/036 | Responsabilidade centralizada |

## Classificação arquitetural

| Evento | Resultado |
|---|---|
| Passo 9 | 12 candidatas elegíveis para futura ADR; 3 com Needs Input; 4 descartadas pelos 3 Es |
| Descartes | DEC-CAND-007, 011, 013, 014; detalhes em `candidatos-descartados.md` |
| Elegíveis | DEC-CAND-001, 002, 003, 004, 005, 006, 008, 009, 010, 012, 015, 016 |

Validação do Passo 13: a sequência definitiva ADR-001..ADR-012 foi conferida em ordem não decrescente, sem alteração de datas históricas.
