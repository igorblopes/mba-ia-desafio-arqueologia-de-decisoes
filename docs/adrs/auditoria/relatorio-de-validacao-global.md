# Relatório de validação global — Passo 25

## 1. Objetivo e escopo

Validar a integridade Git, as restrições de alteração e a consistência global da Entrega 6 antes de uma eventual homologação em clone limpo. Esta etapa não executa o Passo 26 e não representa aprovação final pelo avaliador.

## 2. Referências e baseline

- Repositório original: `https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes.git`.
- Fork local/remoto: `https://github.com/igorblopes/mba-ia-desafio-arqueologia-de-decisoes.git`.
- Branch local: `main`.
- `BASE_COMMIT`: `683762ff17c93179b597bb06c703a80d82d82d06`.
- `HEAD_COMMIT` arquitetural: `89ba715711ffdee5c84a49b252d315845ce307cb`.
- HEAD inicial da validação global: `15eb1dd8e76e8009feb8ff954e36346574f999e5`.
- `origin/main` observado: `e40f1b7f415ccd880717d7909e146c2e5f5fbc99`.
- A branch local está três commits à frente de `origin/main`; não houve push automático.

## 3. Integridade Git e restrições

O repositório não é shallow, o histórico alcançável pelo baseline contém 163 commits, `BASE_COMMIT` existe e é ancestral de `main`. Os objetos Git foram verificados sem operação destrutiva. A comparação contra o baseline não mostrou alterações em `contexto/`, `docs/ARQUITETURA.md`, código, configuração, testes, dependências ou outros caminhos protegidos. As alterações estão limitadas a `README.md`, `docs/adrs/`, `docs/HLD.md` e `docs/c4/`.

A árvore de trabalho e o staging estavam limpos no início e ao final da validação. Não foram encontrados arquivos temporários, artefatos binários ou arquivos sensíveis adicionados pelos commits da entrega. O fork remoto é identificável, mas ainda não contém a referência candidata.

## 4. Entregáveis e consistência

Os entregáveis oficiais existem: 12 ADRs MADR, índice, linha do tempo, grafo Mermaid, quatro descartes, HLD com dez seções, C1/C2/C3, README, matrizes de evidências, registros de IA e auditorias. Os registros operacionais contêm 21 sessões e 21 prompts; o README foi revalidado com esse total. A [matriz de consistência global](matriz-de-consistencia-global.md) não encontrou divergência semântica nova. A [matriz global de critérios](matriz-global-de-criterios-de-aceite.md) distingue `PASS`, `BLOCKED` e `PENDING EXTERNAL VALIDATION`.

## 5. Gates de consistência global

| Gate | Resultado | Fundamentação |
|---|---|---|
| CG01 | PASS | Requisitos do Passo 1 e Passo 25 revisados |
| CG02 | PASS | Origem, fork, branch e remotes identificados |
| CG03 | PASS | Repositório não raso; 163 commits alcançáveis no baseline |
| CG04 | PASS | BASE_COMMIT existente |
| CG05 | PASS | BASE_COMMIT ancestral de `main` |
| CG06 | PASS | Objetos Git íntegros; `git fsck --full` |
| CG07 | PASS | Alterações somente em caminhos autorizados |
| CG08 | PASS | Diferença em caminhos protegidos vazia |
| CG09 | PASS | Commits da entrega revisados; sem rebase/squash/force push |
| CG10 | PASS | Worktree e staging limpos |
| CG11 | PASS | Fontes originais preservadas |
| CG12 | PASS | HEAD arquitetural fixado e ancestral de `main` |
| CG13 | PASS | Entregáveis oficiais presentes |
| CG14 | PASS | 12 ADRs, numeração contínua |
| CG15 | PASS | Evidências, datas e status conferidos |
| CG16 | PASS | Relações e reciprocidades coerentes |
| CG17 | PASS | Cobertura arquitetural rastreável |
| CG18 | PASS | Quatro candidatos descartados fundamentados |
| CG19 | PASS | Divergências e Needs Input preservados |
| CG20 | PASS | Índice corresponde às ADRs |
| CG21 | PASS | Grafo Mermaid corresponde às relações |
| CG22 | PASS | HLD com dez seções e correspondência ao HEAD |
| CG23 | PASS | C1/C2/C3 presentes e semanticamente consistentes |
| CG24 | BLOCKED | Java ausente e Docker sem daemon para comando local |
| CG25 | PASS | HLD, C4, HEAD e ADRs semanticamente integrados |
| CG26 | PASS | README atende aos requisitos documentais observáveis |
| CG27 | PASS | Registros auditados; autenticidade externa permanece limitada |
| CG28 | PASS | Links relativos e identificadores conferidos |
| CG29 | PASS | Relatórios atualizados até o Passo 25 |
| CG30 | PASS | Nenhum temporário/sensível adicionado na entrega |
| CG31 | PASS | Reprodução preliminar documentada; clone limpo é Passo 26 |
| CG32 | BLOCKED | Baseline candidata não está publicada no fork |

## 6. Não conformidades e revalidação

Não há `FAIL` local corrigível. Permanecem dois bloqueios legítimos: compilação local PlantUML e disponibilidade remota da baseline candidata. A validação de links, `git diff --check`, contagens, hashes e escopo foi reexecutada após a auditoria adversarial.

## 7. Parecer da Entrega 6

**BLOQUEADA — IMPEDIMENTOS IDENTIFICADOS.** A documentação e a consistência semântica estão preparadas, mas a entrega não pode ser declarada `APROVADA PARA HOMOLOGAÇÃO` porque um requisito local obrigatório (compilação PlantUML) continua bloqueado e a referência candidata ainda não está no remoto. Isso não é reprovação do conteúdo; é o estado operacional verificável.

## 8. Preparação para o Passo 26

O Passo 26 deverá usar um clone completamente novo da referência candidata, validar o remoto efetivamente publicado, executar o comando PlantUML oficial e reabrir os artefatos sem depender do contexto desta sessão.
