# Relacionamentos candidatos

| ID | Origem | Tipo sugerido | Destino | Evidências | Situação |
|---|---|---|---|---|---|
| REL-001 | DEC-CAND-009 | supersedes | DEC-CAND-002 | EV-ATA-003/004, EV-PM-001 | Pendente de Git |
| REL-002 | DEC-CAND-004 | relates to | DEC-CAND-003 | EV-SLACK-003/005 | Pendente |
| REL-003 | DEC-CAND-009 | depends on | DEC-CAND-010 | EV-EMAIL-002, EV-ATA-004 | Corrigido no Passo 10; criptografia/conversão é pré-condição da unificação |
| REL-004 | DEC-CAND-012 | amends | DEC-CAND-004 | EV-SLACK-005/015 | Pendente de confirmação |
| REL-005 | DEC-CAND-008 | depends on | DEC-CAND-007 | EV-SLACK-009/010 | Indício, não conclusão |
| REL-006 | DEC-CAND-009 | supersedes | DEC-CAND-002 | EV-COD-003..005, EV-COD-024..028 | Corroborado tecnicamente; motivo pendente |
| REL-007 | DEC-CAND-012 | amends | DEC-CAND-004 | EV-COD-009/010, EV-COD-032..034 | Corroborado tecnicamente |
| REL-008 | DEC-CAND-016 | extracts responsibility from | Controllers de agenda/API | EV-COD-035/036 | Corroborado tecnicamente |

## Relações oficiais preparadas — Passo 10

As relações confirmadas e recíprocas estão em [matriz-de-relacionamentos.md](matriz-de-relacionamentos.md). Foram mantidas somente relações permitidas pelo enunciado: `supersedes`, `superseded by`, `amends`, `amended by`, `depends on` e `relates to`.

Validação do Passo 13: as declarações formais foram conferidas contra as ADRs. A consolidação do Passo 14 normalizou 17 declarações textuais em 9 relações conceituais, corrigindo a omissão de duas associações `relates to` da matriz preliminar.
