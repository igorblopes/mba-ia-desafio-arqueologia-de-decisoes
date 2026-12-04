# Transferência para o Passo 14

## Relação definitiva

| ADR | Título | Data | Status | Arquivo | Relacionamentos |
|---|---|---|---|---|---|
| ADR-001 | Adotar monólito Laravel com apresentação Blade no MVP | 2019-04-02 | Accepted | `../ADR-001-monolito-laravel-blade.md` | relates to ADR-002 |
| ADR-002 | Isolar dados por schema PostgreSQL de cada clínica | 2019-05-08 | Superseded | `../ADR-002-isolamento-schema-clinica.md` | superseded by ADR-010; relates to ADR-001 |
| ADR-003 | Processar lembretes por fila Redis e worker dedicado | 2020-02-12 | Accepted | `../ADR-003-filas-lembretes.md` | relates to ADR-004 |
| ADR-004 | Abstrair os canais de envio de lembretes | 2020-03-10 | Accepted | `../ADR-004-canais-lembrete.md` | amended by ADR-011; relates to ADR-003 |
| ADR-005 | Expor a API REST sob `/api/v1` no monólito | 2021-03-02 | Accepted | `../ADR-005-api-v1.md` | relates to ADR-006; relates to ADR-012 |
| ADR-006 | Usar Sanctum para autenticação da API | 2021-03-02 | Accepted | `../ADR-006-sanctum-api.md` | relates to ADR-005 |
| ADR-007 | Separar processos operacionais e configurar health check | 2021-05-11 | Accepted | `../ADR-007-infraestrutura-distribuida.md` | relates to ADR-003; relates to ADR-008 |
| ADR-008 | Usar S3 para anexos e Redis para sessões | 2021-08-10 | Accepted | `../ADR-008-s3-sessoes-redis.md` | relates to ADR-007 |
| ADR-009 | Criptografar campos sensíveis e buscar CPF por hash | 2022-05-10 | Accepted | `../ADR-009-criptografia-hash.md` | relates to ADR-010; ADR-010 depends on ADR-009 |
| ADR-010 | Unificar tabelas clínicas com `tenant_id` e escopo global | 2022-05-20 | Accepted | `../ADR-010-tenant-id-escopo-global.md` | supersedes ADR-002; depends on ADR-009 |
| ADR-011 | Adotar WhatsApp Cloud como canal principal com fallback SMS | 2023-09-12 | Accepted | `../ADR-011-whatsapp-fallback.md` | amends ADR-004 |
| ADR-012 | Extrair o cálculo de disponibilidade para serviço compartilhado | 2025-01-21 | Accepted | `../ADR-012-servico-disponibilidade.md` | relates to ADR-005 |

## Estado para o próximo agente

- 12 ADRs válidas, numeradas de 001 a 012 e ordenadas cronologicamente.
- 11 decisões vigentes (`Accepted`) e 1 decisão substituída (`ADR-002`, `Superseded`).
- Nenhuma decisão `Rejected` ou `Deprecated` selecionada.
- 9 relações conceituais normalizadas e 17 declarações formais extraídas diretamente das ADRs, com pares recíprocos onde aplicável.
- Grafo preliminar e matrizes correspondem às ADRs finais.
- Candidatos descartados pelos 3 Es: DEC-CAND-007, 011, 013 e 014, com justificativas preservadas nos registros do Passo 9.
- Não produzir o README/índice definitivo nesta transferência.

## Entregáveis de validação

- `../auditoria/inventario-final-das-adrs.md`
- `../auditoria/matriz-de-validacao-das-adrs.md`
- `../auditoria/validacao-de-referencias-git.md`
- `../auditoria/procedimento-de-validacao-das-adrs.md`
- `../auditoria/relatorio-de-validacao-das-adrs.md`

## Limitações

Needs Input, divergências documentais e ausência de confirmação operacional continuam preservados. A próxima etapa deve elaborar o índice oficial sem converter lacunas em fatos.
