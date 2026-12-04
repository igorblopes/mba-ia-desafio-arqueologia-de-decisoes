# Matriz de relacionamentos

| Relação | Origem | Tipo | Destino | Evidências | Reciprocidade/metadado |
|---|---|---|---|---|---|
| REL-001 | DEC-CAND-009 | `supersedes` | DEC-CAND-002 | EV-ATA-003/004, EV-GIT-014/015, EV-COD-024..028 | Destino `superseded by`; ADR-002/010 |
| REL-002 | DEC-CAND-004 | `relates to` | DEC-CAND-003 | EV-SLACK-003/005, EV-COD-007/009 | Associação não direcional |
| REL-003 | DEC-CAND-009 | `depends on` | DEC-CAND-010 | EV-EMAIL-002, EV-ATA-004, cronologia 2022-05-10→05-20 | Direção corrigida; unificação depende da pré-condição de segurança |
| REL-004 | DEC-CAND-012 | `amends` | DEC-CAND-004 | EV-SLACK-015/016, EV-COD-032..034 | Destino `amended by`; ADR-011/004 |
| REL-005 | DEC-CAND-008 | `relates to` | DEC-CAND-015 | EV-SLACK-009/010, EV-COD-014..020 | Associação; não prova causalidade AWS |
| REL-006 | DEC-CAND-016 | `relates to` | DEC-CAND-005 | EV-GIT-020, EV-COD-035/036 | Associação entre serviço e consumidor API |
| REL-007 | DEC-CAND-005 | `relates to` | DEC-CAND-006 | EV-SLACK-007/008, EV-COD-011..013 | API e autenticação são decisões distintas e associadas |

Não foram criadas relações transitivas nem relações apenas para conectar nós isolados.

Validação do Passo 13: todas as relações da matriz resolvem para ADRs existentes e correspondem ao grafo e aos metadados finais.

