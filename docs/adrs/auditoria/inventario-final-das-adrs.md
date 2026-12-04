# Inventário final das ADRs

Foram encontrados 12 arquivos `ADR-*.md` diretamente em `docs/adrs/`. Os arquivos homônimos em `investigacao/ciclo-de-vida/` e `auditoria/auditoria-epistemologica/` são fichas auxiliares, não ADRs definitivas.

| ADR ID | Arquivo | Título | Data | Status | Candidato original | Situação |
|---|---|---|---|---|---|---|
| ADR-001 | `ADR-001-monolito-laravel-blade.md` | Adotar monólito Laravel com apresentação Blade no MVP | 2019-04-02 | Accepted | DEC-CAND-001 | Válida |
| ADR-002 | `ADR-002-isolamento-schema-clinica.md` | Isolar dados por schema PostgreSQL de cada clínica | 2019-05-08 | Superseded | DEC-CAND-002 | Válida; substituída |
| ADR-003 | `ADR-003-filas-lembretes.md` | Processar lembretes por fila Redis e worker dedicado | 2020-02-12 | Accepted | DEC-CAND-003 | Válida |
| ADR-004 | `ADR-004-canais-lembrete.md` | Abstrair os canais de envio de lembretes | 2020-03-10 | Accepted | DEC-CAND-004 | Válida |
| ADR-005 | `ADR-005-api-v1.md` | Expor a API REST sob `/api/v1` no monólito | 2021-03-02 | Accepted | DEC-CAND-005 | Válida |
| ADR-006 | `ADR-006-sanctum-api.md` | Usar Sanctum para autenticação da API | 2021-03-02 | Accepted | DEC-CAND-006 | Válida |
| ADR-007 | `ADR-007-infraestrutura-distribuida.md` | Separar processos operacionais e configurar health check | 2021-05-11 | Accepted | DEC-CAND-015 | Válida |
| ADR-008 | `ADR-008-s3-sessoes-redis.md` | Usar S3 para anexos e Redis para sessões | 2021-08-10 | Accepted | DEC-CAND-008 | Válida |
| ADR-009 | `ADR-009-criptografia-hash.md` | Criptografar campos sensíveis e buscar CPF por hash | 2022-05-10 | Accepted | DEC-CAND-010 | Válida |
| ADR-010 | `ADR-010-tenant-id-escopo-global.md` | Unificar tabelas clínicas com `tenant_id` e escopo global | 2022-05-20 | Accepted | DEC-CAND-009 | Válida |
| ADR-011 | `ADR-011-whatsapp-fallback.md` | Adotar WhatsApp Cloud como canal principal com fallback SMS | 2023-09-12 | Accepted | DEC-CAND-012 | Válida |
| ADR-012 | `ADR-012-servico-disponibilidade.md` | Extrair o cálculo de disponibilidade para serviço compartilhado | 2025-01-21 | Accepted | DEC-CAND-016 | Válida |

Templates, relatórios, fichas e documentos de investigação não foram contabilizados como ADRs definitivas. DEC-CAND-007, 011, 013 e 014 permanecem descartadas pelos 3 Es.
