# Classificação das decisões candidatas pelos 3 Es

## Definição operacional

- **Estrutural:** modifica limites, responsabilidades, persistência, contratos, comunicação, segurança ou infraestrutura relevantes.
- **Evidente:** existência e escopo são demonstráveis por fontes pertinentes, com commit e caminho quando aplicável.
- **Estável:** escolha consolidada, duradoura ou historicamente influente; não mero experimento ou ajuste pontual.

`SIM`, `NÃO` e `INDETERMINADO` são classificações metodológicas, não status de ADR.

| ID | Decisão investigada | Estrutural | Evidente | Estável | Evidências principais | Classificação final | Justificativa resumida |
|---|---|---:|---:|---:|---|---|---|
| DEC-CAND-001 | Monólito Laravel/Blade no MVP | SIM | SIM | SIM | EV-ATA-001, EV-GIT-001, EV-COD-001/002 | APROVADA PARA ADR | Estrutura de aplicação e apresentação documentada e implementada |
| DEC-CAND-002 | Isolamento por schema por clínica | SIM | SIM | SIM | EV-ATA-002, EV-GIT-002/003/015, EV-COD-003..005 | APROVADA PARA ADR | Decisão histórica estrutural, consolidada antes de ser substituída |
| DEC-CAND-003 | Redis/fila/worker para lembretes | SIM | SIM | SIM | EV-SLACK-003/004, EV-GIT-004..006, EV-COD-006..008 | APROVADA PARA ADR | Muda processamento e dependências de operação |
| DEC-CAND-004 | Abstração de canais/SMS | SIM | SIM | SIM | EV-SLACK-005/006, EV-GIT-007, EV-COD-009/010 | APROVADA PARA ADR | Contrato e limites de integração persistem e são ampliados |
| DEC-CAND-005 | API REST `/api/v1` | SIM | SIM | SIM | EV-SLACK-007, EV-GIT-008, EV-COD-013 | APROVADA PARA ADR | Contrato público versionado no monólito |
| DEC-CAND-006 | Sanctum para API | SIM | SIM | SIM | EV-SLACK-008, EV-GIT-008/009, EV-COD-011/012 | APROVADA PARA ADR | Mecanismo de autenticação com migration, rotas e consumidor |
| DEC-CAND-007 | Migração VPS→AWS | INDETERMINADO | NÃO | INDETERMINADO | EV-SLACK-009; ausência de implementação AWS verificável | DESCARTADA PELOS 3 Es | Relato não delimita implementação arquitetural reproduzível |
| DEC-CAND-008 | S3 para anexos/Redis para sessões | SIM | SIM | SIM | EV-SLACK-010/011, EV-GIT-011/012, EV-COD-017..020 | APROVADA PARA ADR COM NEEDS INPUT | Mecanismo comprovado; execução externa da migração desconhecida |
| DEC-CAND-009 | `tenant_id`/escopo global | SIM | SIM | SIM | EV-ATA-003/004, EV-PM-001..003, EV-COD-024..028 | APROVADA PARA ADR COM NEEDS INPUT | Substituição estrutural comprovada; completude operacional pendente |
| DEC-CAND-010 | Criptografia/hash antes da unificação | SIM | SIM | SIM | EV-EMAIL-001/002, EV-GIT-013, EV-COD-021..023 | APROVADA PARA ADR | Segurança e persistência alteradas; execução da conversão é lacuna separada |
| DEC-CAND-011 | Experimento Scout/Meilisearch | SIM | SIM | NÃO | EV-SLACK-013/014, EV-GIT-016/017, EV-COD-029..031 | DESCARTADA PELOS 3 Es | Experimento rapidamente revertido e ausente no BASE |
| DEC-CAND-012 | WhatsApp Cloud/fallback SMS | SIM | SIM | SIM | EV-SLACK-015/016, EV-GIT-018/019, EV-COD-032..034 | APROVADA PARA ADR COM NEEDS INPUT | Integração e fallback consolidados; entrega do provedor desconhecida |
| DEC-CAND-013 | Timeout/tries/backoff de SMS | NÃO | INDETERMINADO | INDETERMINADO | EV-SLACK-017; escopo de código não isolado | DESCARTADA PELOS 3 Es | Ajuste localizado sem impacto estrutural demonstrado |
| DEC-CAND-014 | Entrypoint Compose/migrate/seed | NÃO | SIM | NÃO | EV-SLACK-018, EV-GIT-021, EV-COD-037/038 | DESCARTADA PELOS 3 Es | Automação operacional local, não decisão arquitetural duradoura demonstrada |
| DEC-CAND-015 | Scheduler/proxy/healthcheck distribuídos | SIM | SIM | SIM | EV-GIT-010, EV-COD-014..016, Compose BASE | APROVADA PARA ADR | Organização operacional com processos e limites separados |
| DEC-CAND-016 | Serviço de disponibilidade | SIM | SIM | SIM | EV-GIT-020, EV-COD-035/036 | APROVADA PARA ADR | Responsabilidade de domínio extraída e adotada por consumidores |

## Resultado quantitativo

- Aprovadas para ADR: 9 — 001, 002, 003, 004, 005, 006, 010, 015, 016.
- Aprovadas para ADR com Needs Input: 3 — 008, 009, 012.
- Descartadas pelos 3 Es: 4 — 007, 011, 013, 014.
- Pendentes: 0.
- Refutadas: 0.
- Duplicadas/incorporadas: 0; sobreposições foram separadas ou relacionadas explicitamente.

O resultado seleciona 12 decisões, dentro da faixa de 8–16. A lista interna do avaliador não está disponível; nenhuma cobertura dessa lista é declarada.

