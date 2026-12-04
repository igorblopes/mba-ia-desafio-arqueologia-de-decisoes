# Status das decisões

Status oficiais aplicados somente às 12 decisões selecionadas. `Needs Input` aparece como limitação, nunca como status.

| Candidato | Decisão | Status oficial | Adoção | Alteração/substituição | Justificativa |
|---|---|---|---|---|---|
| DEC-CAND-001 | Monólito Laravel/Blade | `Accepted` | Ata e código histórico | Nenhuma substituição comprovada | Escolha inicial adotada |
| DEC-CAND-002 | Schema por clínica | `Superseded` | `7a4da6a`/`797ec44` | `827b1b7` e DEC-CAND-009 | Mecanismo posterior substitui search_path |
| DEC-CAND-003 | Filas/worker | `Accepted` | Job/worker no BASE | Emendas operacionais não substituem a decisão | Adoção consolidada |
| DEC-CAND-004 | Canais/SMS | `Accepted` | Contrato/fábrica no BASE | Amended by DEC-CAND-012 | Abstração permanece |
| DEC-CAND-005 | API v1 | `Accepted` | Rotas v1 no BASE | Nenhuma substituição comprovada | Contrato permanece |
| DEC-CAND-006 | Sanctum | `Accepted` | Middleware/rotas no BASE | Nenhuma substituição comprovada | Auth permanece |
| DEC-CAND-008 | S3/sessões Redis | `Accepted` | Configuração/consumidores no BASE | Execução externa desconhecida | Adoção técnica observável |
| DEC-CAND-009 | tenant_id/escopo global | `Accepted` | Models/migrations/testes no BASE | Supersedes DEC-CAND-002 | Decisão sucessora consolidada |
| DEC-CAND-010 | Criptografia/hash | `Accepted` | Model/HashCpf no BASE | Nenhuma substituição comprovada | Mecanismo permanece |
| DEC-CAND-012 | WhatsApp/fallback | `Accepted` | Canais/configuração no BASE | Amends DEC-CAND-004 | Emenda adotada |
| DEC-CAND-015 | Scheduler/proxy/healthcheck | `Accepted` | Compose/rotas no BASE | Nenhuma substituição comprovada | Componentes permanecem |
| DEC-CAND-016 | Serviço disponibilidade | `Accepted` | Serviço e API no BASE | Nenhuma substituição comprovada | Responsabilidade consolidada |

Os candidatos DEC-CAND-007, 011, 013 e 014 foram descartados no Passo 9 e não recebem status oficial de ADR nesta etapa.

