# Inventário independente de decisões — Passo 24

## Escopo e método

Este inventário foi refeito a partir de `contexto/`, `docs/ARQUITETURA.md`, postmortems, histórico Git e código nos estados relevantes. A matriz consolidada anterior foi usada apenas para apontar caminhos a reconferir; a classificação abaixo foi comparada depois com as ADRs existentes.

## Resultado independente

| Grupo redescoberto | Decisão/mudança | Evidências primárias | Resultado independente | Correspondência |
|---|---|---|---|---|
| Fundação | Monólito Laravel/Blade no MVP | EV-ATA-001; EV-GIT-001; EV-COD-001/002 | Elegível | ADR-001 |
| Tenancy inicial | Schema PostgreSQL por clínica | EV-ATA-002; EV-DOC-003; EV-GIT-002/003; EV-COD-003/004 | Elegível, posteriormente substituída | ADR-002 |
| Lembretes | Fila Redis e worker | EV-SLACK-003/004; EV-GIT-004/006; EV-COD-006/008 | Elegível | ADR-003 |
| Canais | Interface/abstração de canais | EV-SLACK-005; EV-GIT-007; EV-COD-009 | Elegível | ADR-004 |
| API | API REST versionada `/api/v1` | EV-SLACK-007; EV-GIT-008; EV-HEAD-001 | Elegível | ADR-005 |
| Autenticação | Sanctum para a API | EV-SLACK-008; EV-GIT-008/009; EV-COD-011/012 | Elegível | ADR-006 |
| Operação | Proxy, scheduler, worker e health check separados | EV-GIT-010; EV-COD-014..016; EV-HEAD-001 | Elegível | ADR-007 |
| Estado compartilhado | S3 para anexos e Redis para sessões | EV-SLACK-010/011; EV-GIT-011/012; EV-COD-017..020 | Elegível, produção não comprovada | ADR-008 |
| Proteção de dados | Criptografia e hash para busca | EV-EMAIL-001/002; EV-PM-001/002; EV-GIT-013; EV-COD-021..023 | Elegível | ADR-009 |
| Tenancy atual | `tenant_id` e escopo global | EV-ATA-003/004; EV-GIT-014/015; EV-COD-024..028 | Elegível; substitui ADR-002 | ADR-010 |
| Canal adicional | WhatsApp Cloud com fallback SMS | EV-SLACK-015/016; EV-GIT-018/019; EV-COD-032..034 | Elegível, entrega externa não comprovada | ADR-011 |
| Disponibilidade | Serviço compartilhado para cálculo | EV-GIT-020; EV-COD-035/036; EV-HEAD-001 | Elegível como refatoração arquitetural | ADR-012 |

## Candidatos não promovidos

| Candidato | Evidências | Resultado da reaplicação dos 3 Es | Conclusão |
|---|---|---|---|
| DEC-CAND-007 — VPS→AWS | EV-SLACK-009; ausência de caminho/commit AWS | Não demonstrado como decisão estrutural reproduzível | Mantido descartado |
| DEC-CAND-011 — Scout/Meilisearch | EV-SLACK-013/014; EV-GIT-016/017; EV-COD-029..031 | Experimento revertido e ausente no estado final | Mantido descartado |
| DEC-CAND-013 — timeout/tries/backoff SMS | EV-SLACK-017 | Ajuste localizado sem decisão estrutural isolada | Mantido descartado |
| DEC-CAND-014 — entrypoint/migrate/seed | EV-SLACK-018; EV-GIT-021; EV-COD-037/038 | Automação operacional, sem decisão arquitetural duradoura demonstrada | Mantido descartado |

## Falsos positivos e falsos negativos

Não foi confirmado falso positivo entre as 12 ADRs: cada uma tem correspondência documental, Git ou de código compatível com seu escopo. Não foi possível provar ausência de falso negativo porque a lista oculta do avaliador e fontes privadas não estão disponíveis. Isso é uma limitação de completude, não evidência de que exista uma decisão omitida.

## Parecer

O inventário independente converge com as 12 ADRs e com os quatro descartes. A convergência aumenta a confiança na cobertura investigada, mas não autoriza afirmar exaustividade histórica.
