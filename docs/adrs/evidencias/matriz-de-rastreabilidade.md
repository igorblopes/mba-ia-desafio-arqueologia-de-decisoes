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
| AF-025 | O frontend do skeleton foi removido e o estado BASE usa views Blade | Corroborada | EV-COD-001/002, EV-GIT-001 | EV-ATA-001 | DEC-CAND-001 | Corroborada |
| AF-026 | O isolamento por schema foi substituído por tenant_id, contexto e escopo global | Corroborada | EV-COD-003..005, EV-COD-024..028 | EV-ATA-002/003/004 | DEC-CAND-002/009 | Corroborada; completude operacional desconhecida |
| AF-027 | Lembretes passaram de envio síncrono para job em Redis/worker com guards de duplicidade | Corroborada | EV-COD-006..008 | EV-SLACK-003/004 | DEC-CAND-003 | Corroborada; exatamente-uma-vez não comprovado |
| AF-028 | O job de lembrete depende de contrato de canal e fallback configurável | Corroborada | EV-COD-009/010, EV-COD-032..034 | EV-SLACK-005/015 | DEC-CAND-004/012 | Corroborada |
| AF-029 | Sanctum e login por token foram implementados em etapas separadas | Evidência corroborada | EV-COD-011/012/013, EV-GIT-008/009 | EV-SLACK-007/008 | DEC-CAND-005/006 | Corroborada |
| AF-030 | S3, migração de anexos, URLs temporárias e Redis session existem no código | Corroborada | EV-COD-017..020 | EV-SLACK-010/011 | DEC-CAND-008 | Corroborada; execução externa desconhecida |
| AF-031 | CPF cifrado pode ser buscado por HMAC e há comando para converter dados antigos | Corroborada | EV-COD-021..023 | EV-EMAIL-001/002 | DEC-CAND-010 | Corroborada |
| AF-032 | A unificação possui comando de cópia com remapeamento e testes de isolamento | Corroborada | EV-COD-024..028 | EV-PM-001..003, EV-ATA-003/004 | DEC-CAND-009 | Corroborada; execução em produção desconhecida |
| AF-033 | Scout/Meilisearch foi experimento removido por três reverts | Evidência direta/corroborada | EV-COD-029..031, EV-GIT-016/017 | EV-SLACK-013/014 | DEC-CAND-011 | Candidata a descarte |
| AF-034 | WhatsApp Cloud e opt-in persistido alimentam uma cadeia com fallback SMS | Corroborada | EV-COD-032..034 | EV-SLACK-015/016 | DEC-CAND-012 | Corroborada; entrega externa desconhecida |
| AF-035 | Disponibilidade foi extraída dos controllers e adotada pela API | Evidência direta de código | EV-COD-035/036 | — | DEC-CAND-016 | Corroborada |
| AF-036 | Entrypoint aguarda Postgres, executa migrate/seed e sinaliza prontidão | Evidência direta de código | EV-COD-037/038 | EV-SLACK-018 | DEC-CAND-014 | Corroborada; escopo operacional |

## Correspondência com ADRs do Passo 11

As afirmações das candidatas aprovadas estão documentadas em ADR-001..ADR-012 conforme a matriz consolidada. As afirmações relativas a DEC-CAND-007, 011, 013 e 014 permanecem apenas nos registros de investigação e descarte; não foram incorporadas a ADRs.

## Revisão consolidada do Passo 8

| Faixa | Resultado da revisão |
|---|---|
| AF-001..AF-015 | Afirmações documentais preservadas; motivações permanecem limitadas ao que as fontes declaram |
| AF-016..AF-024 | Afirmações Git validadas; associação temporal não foi promovida automaticamente a causalidade |
| AF-025..AF-036 | Afirmações de código cruzadas com documentos/Git; consequências operacionais foram limitadas |
| Formalmente refutadas | Nenhuma afirmação factual foi apagada; a vigência do experimento Meili foi limitada pela ausência no BASE e pelos reverts |
| Divergentes | AF-011 permanece divergente sobre economia da unificação |
| Needs Input | Execução de migrações, produção AWS/S3, entrega de provedores e uso produtivo do entrypoint |

## Auditoria epistemológica — Passo 12

As 36 afirmações rastreáveis foram rechecadas durante a auditoria das 12 ADRs. Nenhuma foi refutada ou removida. AF-034 permanece corroborada, mas sua consequência foi limitada: o código demonstra fallback sequencial, não redução mensurada de dependência nem entrega externa.

## Rastreabilidade da arquitetura atual — Passo 15

As conclusões as-is do HEAD estão rastreadas em `EV-HEAD-001..030`, na [matriz de evidências do HEAD](matriz-de-evidencias-do-head.md) e no [relatório de engenharia reversa](../investigacao/analise-da-arquitetura-no-head.md). A correlação histórica não foi tratada como prova de vigência: ADR-002 foi marcada como não ativa no HEAD e ADRs Accepted com dependências externas foram classificadas como confirmadas apenas no código/configuração observados.

## Rastreabilidade do HLD — Passo 16

As 12 afirmações `HLD-001..012` estão detalhadas em [matriz-de-rastreabilidade-do-hld.md](matriz-de-rastreabilidade-do-hld.md), sempre apontando para `EV-HEAD-*` e para as ADRs aplicáveis quando a correlação histórica é pertinente.

## Rastreabilidade do C4 Nível 1 — Passo 18

O diagrama `docs/c4/horalis-c1.puml` é rastreado em detalhe na [matriz específica do C4 N1](matriz-de-rastreabilidade-c4-n1.md). Todos os elementos e as sete relações apontam para evidências `EV-HEAD-*`, HLD e ADRs aplicáveis; nenhum elemento foi promovido a partir de uma suposição operacional.

## Rastreabilidade do C4 Nível 2 — Passo 19

O diagrama `docs/c4/horalis-c2.puml` é rastreado na [matriz específica do C4 N2](matriz-de-rastreabilidade-c4-n2.md). A matriz cobre os sete containers, os atores herdados, os sistemas externos, os protocolos e as relações internas/externas.

## Rastreabilidade do C4 Nível 3 — Passo 20

O diagrama `docs/c4/horalis-c3.puml` é rastreado na [matriz específica do C4 N3](matriz-de-rastreabilidade-c4-n3.md), cobrindo componentes, arquivos representativos, dependências internas e relações com containers/serviços externos.

## Consolidação global — Passo 22

A cadeia completa está consolidada na [matriz de rastreabilidade global](matriz-de-rastreabilidade-global.md) e na [matriz arquitetural integrada](matriz-de-rastreabilidade-arquitetural-integrada.md). Os relatórios derivados não são tratados como evidência independente.
