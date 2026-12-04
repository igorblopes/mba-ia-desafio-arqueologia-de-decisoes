# Decisões arquiteturais candidatas

Todas são preliminares, sem numeração/status definitivo de ADR.

| ID | Título provisório | Período | Evidências | 3 Es preliminar | Situação | Pendência |
|---|---|---|---|---|---|---|
| DEC-CAND-001 | Monólito Laravel/Blade no MVP | 2019 | EV-ATA-001 | Sim | Pendente | Confirmar Git/HEAD |
| DEC-CAND-002 | Isolamento por schema por clínica | 2019 | EV-ATA-002, EV-DOC-003 | Sim | Pendente | Confirmar transição |
| DEC-CAND-003 | Redis, fila e worker dedicado para lembretes | 2020 | EV-SLACK-003/004 | Sim | Pendente | Confirmar Git/HEAD |
| DEC-CAND-004 | Abstração de canais e SMS Twilio | 2020 | EV-SLACK-005/006 | Sim | Pendente | Separar abstração/provedor |
| DEC-CAND-005 | API REST versionada em /api/v1 | 2021 | EV-SLACK-007 | Sim | Pendente | Confirmar código |
| DEC-CAND-006 | Sanctum para autenticação da API | 2021 | EV-SLACK-008 | Pendente | Pendente | Avaliar independência |
| DEC-CAND-007 | Migração da VPS para AWS | 2021 | EV-SLACK-009 | Sim | Pendente | Confirmar commits |
| DEC-CAND-008 | S3 para anexos e Redis para sessões | 2021 | EV-SLACK-010/011 | Sim | Pendente | Confirmar implementação |
| DEC-CAND-009 | Schema único com tenant_id e escopo global | 2022 | EV-ATA-003/004, EV-PM-001 | Sim | Pendente | Confirmar migração completa |
| DEC-CAND-010 | Criptografia de campo/hash antes da unificação | 2022 | EV-EMAIL-001/002 | Sim | Pendente | Confirmar conversão |
| DEC-CAND-011 | Experimento Scout/Meilisearch | 2023 | EV-SLACK-013/014 | Estabilidade não demonstrada | Pendente de descarte | Confirmar reversões |
| DEC-CAND-012 | WhatsApp Cloud API com fallback SMS | 2023 | EV-SLACK-015/016 | Sim | Pendente | Confirmar HEAD |
| DEC-CAND-013 | Resiliência de jobs de lembrete | 2024 | EV-SLACK-017 | Indeterminado | Pendente | Classificar |
| DEC-CAND-014 | Entrypoint do Compose com espera/migrate/seed | 2025 | EV-SLACK-018 | Indeterminado | Pendente | Classificar |
| DEC-CAND-015 | Infraestrutura distribuída com scheduler/health check/load balancer | 2021 | EV-GIT-010 | Indeterminado | Pendente | Separar migração AWS de componentes operacionais |
| DEC-CAND-016 | Extração do cálculo de disponibilidade para serviço | 2025 | EV-GIT-020 | Indeterminado | Pendente | Engenharia reversa e 3 Es |

## Refinamento técnico do Passo 7

| Candidata | Implementação comprovada | Classificação após código | Relação/pendência |
|---|---|---|---|
| DEC-CAND-001 | Remoção do frontend do skeleton e permanência de views Blade | Corroborada | Motivação depende de ata |
| DEC-CAND-002 | Schema/search_path, migrations tenant e comando de migração | Corroborada; substituída | REL-001 com DEC-CAND-009 |
| DEC-CAND-003 | Redis, worker, job, lock e guarda no processamento | Corroborada | Garantia exatamente-uma-vez não comprovada |
| DEC-CAND-004 | Contrato `CanalLembrete`, fábrica e fallback | Corroborada | Relacionada à fila |
| DEC-CAND-005/006 | API v1, Sanctum, login/token e middleware | Corroborada | Separar contrato API de escolha de auth |
| DEC-CAND-007/015 | Proxy, scheduler separado, healthcheck e Compose | Implementação corroborada; produção desconhecida | AWS não comprovada pelo código |
| DEC-CAND-008 | S3, URL temporária, migração de arquivos e Redis session | Corroborada | Execução da migração desconhecida |
| DEC-CAND-009/010 | tenant_id, escopo global, criptografia, hash e conversão | Corroborada; completude operacional desconhecida | Depende do cruzamento documental |
| DEC-CAND-011 | Scout/Meilisearch introduzido e três reverts | Candidata a descarte técnico | Mecanismo ausente no BASE |
| DEC-CAND-012 | WhatsApp Cloud, opt-in e fallback configurável | Corroborada | Entrega externa não comprovada |
| DEC-CAND-013 | Ajustes de timeout/tries/backoff | Implementação a revisar | Pode ser evolução localizada de resiliência |
| DEC-CAND-014 | Entrypoint aguarda banco, migrate/seed e marker | Implementação corroborada; possivelmente operacional | Não promove automaticamente a ADR |
| DEC-CAND-016 | Serviço de disponibilidade adotado por API | Corroborada como refatoração estrutural | Benefício de desempenho não demonstrado |

## Resultado dos 3 Es — Passo 9

O resultado completo está em [classificacao-dos-3-es.md](classificacao-dos-3-es.md). Foram selecionadas 12 candidatas para avançar, 3 com Needs Input; 4 foram descartadas pelos 3 Es. Nenhum status oficial de ADR foi atribuído.
