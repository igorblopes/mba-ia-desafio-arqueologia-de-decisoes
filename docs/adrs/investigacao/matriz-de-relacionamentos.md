# Matriz de relacionamentos

> Atualização corretiva: este documento preserva o resultado histórico da etapa. Para o estado corrigido (10 relações, link ADR-008, alternativas/divergência e PlantUML exit 0), prevalece a [revalidação dos gaps](../auditoria/revalidacao-dos-gaps.md). Nenhuma aprovação anterior substitui essa reexecução.

| Relação | Origem | Tipo | Destino | Evidências | Reciprocidade/metadado |
|---|---|---|---|---|---|
| REL-001 | DEC-CAND-009 | `supersedes` | DEC-CAND-002 | EV-ATA-003/004, EV-GIT-014/015, EV-COD-024..028 | Destino `superseded by`; ADR-002/010 |
| REL-002 | DEC-CAND-004 | `relates to` | DEC-CAND-003 | EV-SLACK-003/005, EV-COD-007/009 | Associação não direcional |
| REL-003 | DEC-CAND-009 | `depends on` | DEC-CAND-010 | EV-EMAIL-002, EV-ATA-004, cronologia 2022-05-10→05-20 | Direção corrigida; unificação depende da pré-condição de segurança |
| REL-004 | DEC-CAND-012 | `amends` | DEC-CAND-004 | EV-SLACK-015/016, EV-COD-032..034 | Destino `amended by`; ADR-011/004 |
| REL-005 | DEC-CAND-008 | `relates to` | DEC-CAND-015 | EV-SLACK-009/010, EV-COD-014..020 | Associação; não prova causalidade AWS |
| REL-006 | DEC-CAND-016 | `relates to` | DEC-CAND-005 | EV-GIT-020, EV-COD-035/036 | Associação entre serviço e consumidor API |
| REL-007 | DEC-CAND-005 | `relates to` | DEC-CAND-006 | EV-SLACK-007/008, EV-COD-011..013 | API e autenticação são decisões distintas e associadas |
| REL-008 | DEC-CAND-001 | `relates to` | DEC-CAND-002 | EV-ATA-001/002, EV-DOC-002/003 | Associação entre fundação do MVP e tenancy inicial |
| REL-009 | DEC-CAND-010 | `relates to` | DEC-CAND-009 | EV-EMAIL-001/002, EV-ATA-003/004 | Segurança e unificação são decisões relacionadas; dependência formal permanece em REL-003 |

Não foram criadas relações transitivas nem relações apenas para conectar nós isolados. A matriz normalizada contém 9 relações conceituais e 17 declarações textuais nas ADRs, contando as duas relações formais distintas entre ADR-009 e ADR-010.

Validação do Passo 13: todas as relações da matriz resolvem para ADRs existentes e correspondem ao grafo e aos metadados finais. A consolidação do Passo 14 corrigiu a omissão histórica de REL-008 e REL-009, ambas já declaradas nas ADRs.

