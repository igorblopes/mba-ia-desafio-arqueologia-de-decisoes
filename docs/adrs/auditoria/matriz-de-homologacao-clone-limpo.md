# Matriz de homologação em clone limpo — Passo 26

| Verificação | Resultado esperado | Resultado observado | Situação |
|---|---|---|---|
| Origem do clone | Fonte registrada | Repositório local candidato, pois `origin/main` remoto ainda está em `e40f1b7` | PASS com limitação |
| Clone novo | Diretório sem reutilizar worktree | `work/homologacao-passo-26-5450681` criado com `git clone --no-local` | PASS |
| Alternates | Ausente | `.git/objects/info/alternates` ausente | PASS |
| Partial clone | Ausente | Configurações `partialclone/promisor` ausentes | PASS |
| Commit candidato | Correspondência exata | Clone e candidato: `545068111244d0af3a76aa12f665c07a47cdec4c` | PASS |
| Árvore inicial | Limpa | `git status --short --untracked-files=all` vazio | PASS |
| Histórico | Completo, não shallow | `false`; 163 commits alcançáveis pelo baseline | PASS |
| BASE_COMMIT | Acessível | `683762ff17c93179b597bb06c703a80d82d82d06` existe | PASS |
| HEAD_COMMIT arquitetural | Acessível e ancestral | `89ba715711ffdee5c84a49b252d315845ce307cb` existe e é ancestral | PASS |
| Ancestralidade do baseline | Exit code 0 | `git merge-base --is-ancestor`: 0 | PASS |
| Objetos Git | Íntegros | `git fsck --full --no-progress` sem saída | PASS |
| Caminhos protegidos | Sem diferenças | Diff contra BASE em código, configuração, testes e rastros: vazio | PASS |
| Entregáveis oficiais | Todos presentes | README, índice, HLD, C1/C2/C3, 12 ADRs e matrizes presentes | PASS |
| ADRs | 8–16, contínuas e cronológicas | 12 ADRs, `ADR-001..ADR-012` | PASS |
| Evidências históricas | Acessíveis no clone | Catálogo, matrizes e fontes versionadas presentes | PASS |
| Relacionamentos | Consistentes | 9 relações e grafo disponíveis | PASS |
| Descartes | Pelo menos 4 fundamentados | 4 candidatos descartados | PASS |
| Índice/grafo | Consistentes | Índice e Mermaid presentes; links internos válidos | PASS |
| HLD | Dez seções e correspondência ao HEAD | Validado contra a versão candidata | PASS |
| C4 Nível 1 | Sintaxe/compilação válida | Arquivo presente; compilação não executada | BLOCKED |
| C4 Nível 2 | Sintaxe/compilação válida | Arquivo presente; compilação não executada | BLOCKED |
| C4 Nível 3 | Sintaxe/compilação válida | Arquivo presente; compilação não executada | BLOCKED |
| PlantUML global | Exit code 0 | Java ausente; Docker sem daemon funcional | BLOCKED |
| README | Autossuficiente e transparente | 2 prompts, 2 erros, limitações e ordem de leitura presentes | PASS |
| Links | Sem links quebrados acionáveis | 0 links quebrados; placeholders de templates foram excluídos da avaliação | PASS |
| Registros de IA | Contagens e evidências coerentes | 21 sessões, 21 prompts, 6 erros | PASS |
| Disponibilidade remota | Commit candidato no fork | `origin/main=e40f1b7`; candidato não publicado | PENDING EXTERNAL VALIDATION |

## Identificação da versão

| Atributo | Valor |
|---|---|
| Origem do clone | Repositório local candidato via `--no-local` |
| Branch | `main` |
| BASE_COMMIT | `683762ff17c93179b597bb06c703a80d82d82d06` |
| HEAD_COMMIT arquitetural | `89ba715711ffdee5c84a49b252d315845ce307cb` |
| Commit candidato | `545068111244d0af3a76aa12f665c07a47cdec4c` |
| Commit homologado | Não emitido; homologação bloqueada pelo PlantUML |
| Correspondência da versão | Clone corresponde exatamente ao candidato local |
| Histórico completo | Sim, não shallow |
| Independência do clone | Sim, sem alternates/partial clone; origem local limita a confirmação pública |
