# Matriz final de critérios de aceite — Passo 28

> Atualização corretiva: este documento preserva o resultado histórico da etapa. Para o estado corrigido (10 relações, link ADR-008, alternativas/divergência e PlantUML exit 0), prevalece a [revalidação dos gaps](revalidacao-dos-gaps.md). Nenhuma aprovação anterior substitui essa reexecução.

Esta matriz foi reconstruída a partir de `docs/adrs/planejamento/analise-do-brief.md` e confrontada com a execução dos Passos 26 e 27. `PASS` significa verificação efetiva; `PENDING EXTERNAL` depende de fork/avaliador; `BLOCKED` indica requisito obrigatório não executado.

| ID | Critério oficial | Origem | Evidência | Validação executada | Resultado | Status |
|---|---|---|---|---|---|---|
| CA-ADR-001 | 8–16 ADRs diretas, nomes/numeração válidos e ordem cronológica | Passo 1 | 12 `ADR-*.md` | Listagem/parser | 12 contínuas e cronológicas | PASS |
| CA-ADR-002 | Status, data e estrutura MADR | Passo 1 | Front matter/seções das ADRs | Parser e leitura | Válidos nas 12 ADRs | PASS |
| CA-ADR-003 | Uma decisão por ADR e nenhum caso não-ADR | Passo 1 | ADRs, índice, descartes | Auditoria semântica | Nenhuma duplicata confirmada | PASS |
| CA-ADR-004 | Hash e caminho reais | Passo 1 | Citações nas ADRs | 29 hashes com `git cat-file` | Todos válidos | PASS |
| CA-ADR-005 | Datas compatíveis com rastros/janelas | Passo 1 | Timeline, fontes, commits | Cruzamento histórico | Compatíveis | PASS |
| CA-ADR-006 | Cobertura mínima da lista interna | Passo 1 | 12 decisões reconstruídas | Comparação com fontes acessíveis | Lista oculta não disponível | PENDING EXTERNAL |
| CA-ADR-007 | Casos não-ADR excluídos | Passo 1 | Quatro descartes | Reaplicação dos 3 Es | Não promovidos | PASS |
| CA-ADR-008 | Relações permitidas e recíprocas | Passo 1 | Índice, grafo, metadados | Comparação cruzada | Consistentes | PASS |
| CA-ADR-009 | Needs Input para lacunas | Passo 1 | `needs-input.md` e ADRs | Leitura cruzada | Preservados | PASS |
| CA-ADR-010 | Divergências justificadas | Passo 1 | `divergencias.md` | Leitura cruzada | Registradas | PASS |
| CA-IDX-001 | Índice completo | Passo 1 | `docs/adrs/README.md` | Comparação ADR↔índice | Completo | PASS |
| CA-IDX-002 | Timeline, Mermaid e 4+ descartes | Passo 1 | Índice oficial | Leitura/contagem | Presentes e coerentes | PASS |
| CA-IDX-003 | Descartes fundamentados pelos 3 Es | Passo 1 | `candidatos-descartados.md` | Leitura das fichas | Quatro fundamentados | PASS |
| CA-HLD-001 | HLD com dez seções | Passo 1 | `docs/HLD.md` | Checklist de headings | Dez presentes | PASS |
| CA-HLD-002 | HLD corresponde ao HEAD | Passo 1 | HLD, código, EV-HEAD | Cruzamento arquitetural | Consistente semanticamente | PASS |
| CA-HLD-003 | HLD liga ADRs vigentes | Passo 1 | Links no HLD | Verificação de links | Válidos | PASS |
| CA-C4-001 | Três PlantUML com biblioteca C4 | Passo 1 | `docs/c4/*.puml` | Parser textual | Arquivos/includes presentes | PASS |
| CA-C4-002 | Compilação oficial dos três diagramas | Passo 1 | Comando PlantUML | Java/Docker indisponíveis | Não executado | BLOCKED |
| CA-C4-003 | C1/C2/C3 atuais e consistentes | Passo 1 | C4, HLD, HEAD | Auditoria semântica | Consistência semântica; compilação pendente | PASS WITH LIMITATION |
| CA-README-001 | Ferramentas, papéis e localização | Passo 1 | README | Leitura | Presentes | PASS |
| CA-README-002 | Ordem da investigação | Passo 1 | README | Leitura | Presente | PASS |
| CA-README-003 | Dois prompts em blocos de código | Passo 1 | README PROMPT-020/021 | Contagem/leitura | Dois blocos comprováveis | PASS |
| CA-README-004 | Dois erros reais com evidência/correção | Passo 1 | README ERRO-001/006 | Leitura cruzada | Dois casos comprovados | PASS |
| CA-README-005 | Ordem de leitura e entregáveis | Passo 1 | README | Links/checklist | Presente | PASS |
| CA-GIT-001 | Fork público, main e histórico intacto | Passo 1 | Remotes/Git | `ls-remote`, clone local | Fork contém `b43bc89`, mas não contém os artefatos do Passo 28 | PENDING EXTERNAL |
| CA-GIT-002 | Somente caminhos autorizados | Passo 1 | Diff BASE..main | Diff protegido/escopo | Sem alterações fora do escopo | PASS |

## Resultado quantitativo

Dos 26 critérios: 22 `PASS`, 1 `PASS WITH LIMITATION`, 2 `PENDING EXTERNAL` e 1 `BLOCKED`.

O percentual de atendimento obrigatório não é 100%; portanto, o gate de publicação permanece fechado.
