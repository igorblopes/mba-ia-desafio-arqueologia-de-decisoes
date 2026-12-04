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
