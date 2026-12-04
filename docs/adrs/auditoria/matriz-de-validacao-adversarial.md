# Matriz de validação adversarial — Passo 24

| Validação ID | Gate | Requisito | Procedimento | Evidências | Resultado inicial | Correção | Resultado final |
|---|---|---|---|---|---|---|---|
| AA-VAL-001 | AA01 | Baseline e referências íntegros | Validar commits, ancestralidade, caminhos e hashes | Git; BASE `683762f`; HEAD arquitetural `89ba715` | PASS | — | PASS |
| AA-VAL-002 | AA02 | Rastreabilidade documental redescoberta | Recontar fontes e comparar catálogo com rastros | `contexto/`; `docs/ARQUITETURA.md`; catálogo | PASS | — | PASS |
| AA-VAL-003 | AA03 | Histórico Git redescoberto | Verificar commits primários citados e caminhos | EV-GIT-001..021; hashes presentes | PASS | — | PASS |
| AA-VAL-004 | AA04 | Cobertura cronológica | Comparar datas das fontes, commits e ADRs | Índice; timeline; metadados | PASS | — | PASS |
| AA-VAL-005 | AA05 | Dimensões arquiteturais cobertas | Cruzar tenancy, dados, operação, interfaces e observabilidade | HLD; C4; matriz de cobertura | PASS | — | PASS |
| AA-VAL-006 | AA06 | Inventário independente | Reexecutar descoberta sem tomar a matriz como prova | Inventário independente; fontes primárias | PASS | — | PASS |
| AA-VAL-007 | AA07 | Regra dos 3 Es reaplicada | Reavaliar 12 promovidas e 4 descartes | Classificação 3 Es; candidatos | PASS | — | PASS |
| AA-VAL-008 | AA08 | Falsos negativos investigados | Comparar inventário com fontes locais e registrar limite externo | Inventário; LEIA-ME; lista oculta indisponível | BLOCKED | Preservar limitação explícita | BLOCKED |
| AA-VAL-009 | AA09 | Falsos positivos investigados | Tentar refutar cada ADR com ausência/contradição | ADRs; evidências; matriz contestada | PASS | — | PASS |
| AA-VAL-010 | AA10 | Granularidade das ADRs | Comparar decisões e mudanças de mecanismo | 12 ADRs; 16 candidatas | PASS | — | PASS |
| AA-VAL-011 | AA11 | Referências válidas | Verificar links, hashes e caminhos | validações anteriores; links relativos | PASS | — | PASS |
| AA-VAL-012 | AA12 | Semântica das evidências | Separar fato, inferência e desconhecido | catálogo; rastreabilidade; ADRs | PASS | — | PASS |
| AA-VAL-013 | AA13 | Motivações sustentadas | Procurar fonte contemporânea para cada motivação | atas, Slack, postmortems, e-mails | PASS | — | PASS |
| AA-VAL-014 | AA14 | Alternativas sustentadas | Procurar alternativas explicitamente registradas | ADRs; Slack; atas | PASS | Ressalvas mantidas onde ausência foi registrada | PASS |
| AA-VAL-015 | AA15 | Consequências sustentadas | Comparar consequências com código observável | ADRs; EV-COD; EV-HEAD | PASS | — | PASS |
| AA-VAL-016 | AA16 | Datas compatíveis | Reconciliar datas atribuídas e janelas Git | timeline; commits | PASS | — | PASS |
| AA-VAL-017 | AA17 | Status fundamentados | Recontar Accepted/Superseded e reciprocidade | índice; front matter; grafo | PASS | — | PASS |
| AA-VAL-018 | AA18 | Relacionamentos | Auditar direção e duplicidade das nove relações | metadados; grafo; REL-* | PASS | — | PASS |
| AA-VAL-019 | AA19 | Divergências tratadas | Conferir DIV-001..004 e atualizações | divergências; ADRs | PASS | — | PASS |
| AA-VAL-020 | AA20 | Needs Input tratados | Conferir desconhecidos e bloqueios sem resolver por inferência | needs-input; ADRs | PASS | — | PASS |
| AA-VAL-021 | AA21 | Descartes reavaliados | Reaplicar 3 Es aos quatro descartes | candidatos-descartados; inventário | PASS | — | PASS |
| AA-VAL-022 | AA22 | Lista oculta | Avaliar procedimento e transparência, sem supor seu conteúdo | README; relatório; transferência | PASS | — | PASS |
| AA-VAL-023 | AA23 | HEAD independente | Recontar containers/componentes a partir do código | EV-HEAD-001; HLD; C4 | PASS | — | PASS |
| AA-VAL-024 | AA24 | HLD | Conferir dez seções e correspondência bidirecional | HLD; matriz HLD | PASS | — | PASS |
| AA-VAL-025 | AA25 | C4 N1 | Conferir atores, sistema, externos e relações | C1; catálogo C1 | PASS | — | PASS |
| AA-VAL-026 | AA26 | C4 N2 | Conferir sete containers, fronteira e protocolos | C2; catálogo C2 | PASS | S3 já corrigido no Passo 21 | PASS |
| AA-VAL-027 | AA27 | C4 N3 | Conferir dez componentes e 26 relações | C3; catálogo C3 | PASS | — | PASS |
| AA-VAL-028 | AA28 | Histórico versus atual | Conferir exclusão de schema obsoleto do C4 atual | ADR-002/010; C1/C2/C3 | PASS | — | PASS |
| AA-VAL-029 | AA29 | Registros de IA | Auditar contagens, briefs recuperados e limites de autenticidade | sessões; prompts; erros; README | PASS | README 18/18→19/19 | PASS |
| AA-VAL-030 | AA30 | Correções e regressão | Reexecutar links, contagens, diff e consistência | `git diff --check`; links; matrizes | PASS | Atualizar artefatos do Passo 24 | PASS |
| AA-VAL-031 | AA31 | Integridade do repositório | Verificar branch, histórico, arquivos fora do escopo e não rastreados | Git status/diff; commits | PASS | — | PASS |
| AA-VAL-032 | AA32 | Preparação global | Verificar pendências e condições para Passo 25 | relatório; transferência | BLOCKED | Java/Docker continuam indisponíveis | BLOCKED |

`BLOCKED` significa que a verificação depende de estado externo ou ferramenta indisponível; não significa aprovação implícita.
