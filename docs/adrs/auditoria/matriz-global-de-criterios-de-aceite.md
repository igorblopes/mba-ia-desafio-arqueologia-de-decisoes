# Matriz global de critérios de aceite — Passo 25

> Atualização corretiva: este documento preserva o resultado histórico da etapa. Para o estado corrigido (10 relações, link ADR-008, alternativas/divergência e PlantUML exit 0), prevalece a [revalidação dos gaps](revalidacao-dos-gaps.md). Nenhuma aprovação anterior substitui essa reexecução.

Legenda: `PASS` = verificado localmente; `BLOCKED` = verificação local impossibilitada; `PENDING EXTERNAL VALIDATION` = depende de avaliador, publicação ou clone limpo. A situação não representa aprovação final do desafio.

| Critério ID | Requisito oficial | Entregável | Evidência | Procedimento executado | Resultado observado | Situação |
|---|---|---|---|---|---|---|
| CA-ADR-001 | 8–16 ADRs diretas, nomes/numeração válidos e ordem cronológica | `docs/adrs/ADR-001..012` | 12 arquivos, datas 2019–2025 | Listagem e parser de metadados | 12 ADRs contínuas e cronológicas | PASS |
| CA-ADR-002 | Status, data e estrutura MADR | ADRs | Front matter e seções | Leitura/parsing das 12 ADRs | Status permitido e datas ISO presentes | PASS |
| CA-ADR-003 | Uma decisão por ADR e nenhum caso não-ADR | ADRs, índice, descartes | 12 fichas e 4 descartes | Comparação semântica | Nenhuma duplicata confirmada | PASS |
| CA-ADR-004 | Hash e caminho reais | ADRs/evidências | EV-GIT/EV-COD e commits verificáveis | `git cat-file`/paths | Referências existentes | PASS |
| CA-ADR-005 | Datas compatíveis com rastros/janelas | ADRs/timeline | Fontes e commits | Cruzamento cronológico | Datas compatíveis | PASS |
| CA-ADR-006 | Cobrir ao menos 8 decisões da lista interna | ADRs | 12 decisões reconstruídas | Comparação com fontes locais | Mínimo excedido; lista oculta não observável | PENDING EXTERNAL VALIDATION |
| CA-ADR-007 | Não promover casos não-ADR | Índice/descartes | 4 candidatos descartados | Reaplicação dos 3 Es | Descartes não viraram ADR | PASS |
| CA-ADR-008 | Relações válidas, links e reciprocidade | ADRs/índice/grafo | 9 relações normalizadas | Auditoria de metadados | Relações coerentes | PASS |
| CA-ADR-009 | Needs Input para lacunas | ADRs/needs-input | NI-001..NI-019 | Leitura cruzada | Lacunas preservadas | PASS |
| CA-ADR-010 | Divergências justificadas | `divergencias.md` | DIV-001..DIV-004 | Leitura cruzada | Situações e fontes registradas | PASS |
| CA-IDX-001 | Índice completo | `docs/adrs/README.md` | Catálogo de 12 ADRs | Comparação com arquivos | Número, título, data, status e links presentes | PASS |
| CA-IDX-002 | Timeline, Mermaid e 4+ descartes | Índice | Timeline, grafo, 4 descartes | Leitura e contagem | Conteúdo presente e consistente | PASS |
| CA-IDX-003 | Descartes fundamentados pelos 3 Es | `candidatos-descartados.md` | DEC-CAND-007/011/013/014 | Leitura das fichas | Quatro descartes fundamentados | PASS |
| CA-HLD-001 | HLD com 10 seções | `docs/HLD.md` | Seções 1–10 | Checklist de headings | Dez seções presentes | PASS |
| CA-HLD-002 | HLD retrata HEAD, sem obsoletos/omissões | HLD | EV-HEAD; matriz integrada | Cruzamento HLD/HEAD/C4 | Cobertura semântica aprovada | PASS |
| CA-HLD-003 | HLD liga ADRs vigentes | HLD/ADRs | Links ADR | Verificação de referências | Links válidos | PASS |
| CA-C4-001 | Três PlantUML com níveis e biblioteca C4 | `docs/c4/*.puml` | C1/C2/C3 e includes | Parser textual | Arquivos e includes presentes | PASS |
| CA-C4-002 | Compilar os três com comando oficial | C4 | Java/JAR/Docker | Tentativa local | Java ausente; daemon Docker indisponível | BLOCKED |
| CA-C4-003 | C1/C2/C3 atuais e consistentes | C4/HLD/HEAD | Catálogos e render remoto anterior | Auditoria semântica | Consistência aprovada; compilação local pendente | PASS |
| CA-README-001 | Ferramentas e papéis documentados | README | Seções 3–4 | Leitura | Presentes | PASS |
| CA-README-002 | Ordem da investigação | README | Seção 12 | Leitura | Presente | PASS |
| CA-README-003 | Dois prompts em blocos | README/registros | PROMPT-020/021 | Contagem/leitura | Dois trechos recuperados; 22 prompts registrados no total após SES/PROMPT-026 | PASS |
| CA-README-004 | Dois erros reais com evidência/correção | README/registro | ERRO-001/006 | Leitura cruzada | Dois casos demonstrados | PASS |
| CA-README-005 | Localização e ordem de leitura | README | Seções 9 e 12 | Leitura | Presentes | PASS |
| CA-GIT-001 | Fork/main, ancestralidade e histórico | Git/remotes | origin/upstream; 163 commits | `git log`, `merge-base`, `ls-remote` | Histórico local íntegro; remoto não contém commits candidatos | PENDING EXTERNAL VALIDATION |
| CA-GIT-002 | Somente caminhos autorizados | Diff BASE..main | `git diff --name-status` | Auditoria de escopo | Apenas `README.md`, `docs/adrs/`, `docs/HLD.md`, `docs/c4/` | PASS |

## Critérios externos ou posteriores

Permanecem dependentes do avaliador ou do Passo 26: cobertura exata da lista oculta, renderização no GitHub, homologação em clone completamente novo e confirmação de publicação da referência candidata no fork. Eles não foram convertidos em `PASS` por inferência.
