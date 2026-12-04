# Análise do brief e dos critérios de aceite

> Artefato intermediário do Passo 1. Fonte primária: README.md do repositório base. Não é uma ADR.

## 1. Sumário executivo

O desafio pede reconstruir, com evidências, as decisões arquiteturais que moldaram o Horalis entre 2019 e 2025 e documentar a arquitetura vigente no HEAD. A entrega final é um fork público na branch main com 8–16 ADRs MADR, índice das decisões, HLD atual, C4 níveis 1–3 e README do processo de uso da IA.

O ponto central é a rastreabilidade: motivos, datas, alternativas, relações e consequências devem vir de commits e arquivos reais, ou ser marcados como Needs Input quando não houver resposta. A lista interna do avaliador não é divulgada e não deve ser inventada.

## 2. Contexto e entendimento

O Horalis é um SaaS de agendamento para clínicas. Seu conhecimento arquitetural está disperso no código, histórico Git, documento de arquitetura de 2019, postmortem e exports de atas, e-mail e Slack. O código e Git mostram o que mudou e quando; os rastros podem explicar o porquê, mas são incompletos e podem divergir. O trabalho deve separar fato, inferência e ausência de informação.

Obrigatório: artefatos, estruturas, critérios, restrições, preservação do histórico, fork público e evidências. Recomendado: rodar a aplicação, escolher livremente ferramentas de IA, usar plugins como ponto de partida, compilar diagramas cedo e manter link do enunciado. Delegado: organização da investigação, prompts, ferramentas e tratamento documentado das divergências. Dependente do avaliador: lista interna, janelas, casos não-ADR e cobertura exata.

## 3. Objetivos

1. Reconstruir decisões históricas com evidências.
2. Representar o estado atual no HLD e C1/C2/C3.
3. Preservar código, rastros e histórico.
4. Registrar condução, prompts e erros reais da IA.
5. Tornar decisões navegáveis por índice, timeline e grafo.
6. Explicitar lacunas, divergências, riscos e candidatos descartados.

## 4. Inventário dos entregáveis

| Entregável | Localização/formato | Conteúdo obrigatório | Dependências | Validação |
|---|---|---|---|---|
| ADRs | docs/adrs/ADR-NNN-titulo-em-kebab-case.md | 8–16; decisão única; MADR; status; data; contexto; opções; decisão; consequências; evidências | Código, Git e rastros | Listagem, Git, cobertura e julgamento |
| Índice | docs/adrs/README.md | Lista, linha do tempo, Mermaid, 4+ candidatos descartados pela regra dos 3 Es | ADRs e relações | GitHub e coerência |
| HLD | docs/HLD.md | Objetivo técnico; arquitetura geral; componentes; fluxo; dados; interfaces; escalabilidade; segurança; observabilidade; riscos | HEAD e ADRs vigentes | Código, links e lista interna |
| C4 | docs/c4/, um .puml por nível | C1 contexto; C2 containers e tecnologia/protocolo; C3 componentes da aplicação; biblioteca C4 | HLD e estado atual | PlantUML e inspeção |
| README | README.md | Ferramentas/papéis; ordem; 2 prompts; 2 erros concretos; navegação | Registro contínuo | Leitura |
| Fork | Público, branch main, clone completo | Base ancestral, commits por cima, sem reescrita | Todos os artefatos | Comandos Git |

## 5. Matriz de requisitos

| ID | Categoria | Requisito | Referência | Obrigatoriedade | Entregável | Aceite |
|---|---|---|---|---|---|---|
| REQ-ADR-001 | ADR | Criar 8–16 ADRs diretamente em docs/adrs | Requisitos ADR | Obrigatório | ADRs | CA-ADR-001 |
| REQ-ADR-002 | ADR | Usar nome ADR-NNN-titulo-em-kebab-case.md e numeração desde 001, contínua e cronológica | Requisitos/aceite | Obrigatório | ADRs | CA-ADR-001 |
| REQ-ADR-003 | ADR | Uma decisão por ADR, em MADR | Requisitos/aceite | Obrigatório | ADRs | CA-ADR-003 |
| REQ-ADR-004 | ADR | Incluir status permitido e data AAAA-MM-DD | Requisitos/aceite | Obrigatório | ADRs | CA-ADR-002 |
| REQ-ADR-005 | ADR | Incluir contexto, opções, decisão e consequências positivas/negativas | Requisitos/aceite | Obrigatório | ADRs | CA-ADR-002 |
| REQ-ADR-006 | ADR | Citar ao menos um hash e um caminho reais e verificáveis | Aceite ADR | Obrigatório | ADRs | CA-ADR-004 |
| REQ-ADR-007 | ADR | Data coincidir com commit/rastro e janela da decisão | Aceite ADR | Obrigatório | ADRs | CA-ADR-005 |
| REQ-ADR-008 | ADR | Cobrir pelo menos 8 decisões da lista interna | Aceite ADR | Obrigatório | ADRs | CA-ADR-006 |
| REQ-ADR-009 | ADR | Não registrar casos que não pedem ADR | Aceite ADR | Obrigatório | ADRs/índice | CA-ADR-007 |
| REQ-ADR-010 | ADR | Registrar relações permitidas, com link e reciprocidade de substituição/emenda | Requisitos/aceite | Condicional | ADRs/índice | CA-ADR-008 |
| REQ-ADR-011 | ADR | Usar Needs Input para lacunas e registrar divergências com justificativa | Requisitos/aceite | Condicional | ADRs | CA-ADR-009/010 |
| REQ-IDX-001 | Índice | Criar docs/adrs/README.md com todas as ADRs, número, título, status, data e link | Requisitos/aceite | Obrigatório | Índice | CA-IDX-001 |
| REQ-IDX-002 | Índice | Incluir linha do tempo, Mermaid coerente e 4+ candidatos descartados pela regra dos 3 Es | Requisitos/aceite | Obrigatório | Índice | CA-IDX-002/003 |
| REQ-HLD-001 | HLD | Criar HLD do HEAD com as 10 seções oficiais | Requisitos/aceite | Obrigatório | HLD | CA-HLD-001 |
| REQ-HLD-002 | HLD | Não incluir mecanismos removidos, omitir containers atuais ou deixar de linkar ADRs vigentes | Aceite HLD | Obrigatório | HLD | CA-HLD-002/003 |
| REQ-C4-001 | C4 | Criar PlantUML para níveis 1, 2 e 3, com nível no nome e biblioteca C4 | Requisitos/aceite | Obrigatório | C4 | CA-C4-001 |
| REQ-C4-002 | C4 | Compilar os três com o comando oficial; C1 contexto; C2 containers/tecnologia; C3 componentes | Aceite C4 | Obrigatório | C4 | CA-C4-002/003 |
| REQ-README-001 | README | Documentar ferramentas/papéis, ordem de investigação e localização da entrega | Aceite README | Obrigatório | README | CA-README-001/002/005 |
| REQ-README-002 | README | Incluir 2 prompts em blocos de código e 2 erros reais com evidência/correção | Aceite README | Obrigatório | README | CA-README-003/004 |
| REQ-GIT-001 | Git | Fork público, main, clone sem depth, base ancestral e histórico não reescrito | Repositório/aceite | Obrigatório | Fork | CA-GIT-001 |
| REQ-ENT-001 | Entrega | Alterar somente docs/adrs/, docs/HLD.md, docs/c4/ e README.md | Restrições | Obrigatório | Todo o fork | CA-GIT-002 |
| RES-001 | Restrição | Não alterar código, configuração, testes, rastros; não corrigir bugs/refatorar | Restrições | Obrigatório | Nenhum fora do escopo | CA-GIT-002 |
| RES-002 | Restrição | Não criar decisões, PRD, RFC, FDD, LLD, C4 nível 4, guidelines ou manutenção automática | Fora de escopo | Obrigatório | Nenhum | CA-GIT-002 |
| RES-003 | Restrição | Não especular sobre o interior do app mobile; registrar fonte incompleta em vez de corrigi-la | Fora de escopo | Obrigatório | HLD/C4 | CA-HLD-002/CA-C4-003 |
| RES-004 | Restrição | Não fabricar evidências, prompts ou erros de IA | Regras do Passo 1 | Obrigatório | Planejamento/README | — |
| RES-005 | Limite | Rodar a aplicação é opcional e não é critério de aceite | Repositório base | Recomendação | Investigação | — |

**Contagem:** 27 requisitos/limitações: ADR 11; índice 2; HLD 2; C4 2; README 2; Git 1; entrega 1; restrições/limites 6.

## 6. Matriz de critérios de aceite

Todos começam como Pendente.

| ID | Critério | Requisitos | Evidência | Método | Tipo | Status |
|---|---|---|---|---|---|---|
| CA-ADR-001 | 8–16 ADRs diretas, nome/numeração válidos e ordem cronológica | REQ-ADR-001/002 | Listagem e metadados | Script + leitura | Híbrida | Pendente |
| CA-ADR-002 | Status permitido, data válida e seções MADR em cada ADR | REQ-ADR-004/005 | Arquivos ADR | Parser + leitura | Híbrida | Pendente |
| CA-ADR-003 | Uma decisão por ADR e nenhum caso não-ADR | REQ-ADR-003/009 | Escopo e lista interna | Leitura semântica | Dependente da lista interna | Pendente |
| CA-ADR-004 | Hash e caminho citados são reais | REQ-ADR-006 | Saídas Git | git cat-file e git log | Automatizada | Pendente |
| CA-ADR-005 | Data coincide com commit/rastro e janela | REQ-ADR-007 | Data e fontes | Cruzamento | Híbrida/dependente da lista interna | Pendente |
| CA-ADR-006 | Cobertura mínima de 8 decisões | REQ-ADR-008 | Mapa de cobertura | Cruzamento | Dependente da lista interna | Pendente |
| CA-ADR-007 | Casos não-ADR não aparecem como ADR | REQ-ADR-009 | Classificação | Cruzamento | Dependente da lista interna | Pendente |
| CA-ADR-008 | Relações sustentadas, linkadas, recíprocas e Superseded quando aplicável | REQ-ADR-010 | Metadados/grafo | Parser + leitura | Híbrida/dependente da lista interna | Pendente |
| CA-ADR-009 | Needs Input em lacunas sem especulação | REQ-ADR-011, RES-003/004 | Marcações/fonte | Leitura cruzada | Semântica | Pendente |
| CA-ADR-010 | Divergências registradas e fonte adotada justificada | REQ-ADR-011 | Registro de divergência | Leitura cruzada | Semântica | Pendente |
| CA-IDX-001 | Índice completo com número, título, status, data e link | REQ-IDX-001 | README das ADRs | Checklist | Manual | Pendente |
| CA-IDX-002 | Mermaid renderiza e corresponde aos metadados | REQ-IDX-002 | Grafo e metadados | Renderização/comparação | Híbrida | Pendente |
| CA-IDX-003 | 4+ descartados com evidência e 3 Es | REQ-IDX-002 | Lista e fontes | Leitura | Manual | Pendente |
| CA-HLD-001 | HLD cobre as 10 seções | REQ-HLD-001 | HLD | Checklist | Híbrida | Pendente |
| CA-HLD-002 | HLD retrata HEAD, inclui containers atuais e não especula/remete removidos | REQ-HLD-002, RES-003 | Código, compose e HLD | Cruzamento | Manual/dependente da lista interna | Pendente |
| CA-HLD-003 | HLD linka ADRs vigentes | REQ-HLD-002 | Links | Verificação | Híbrida | Pendente |
| CA-C4-001 | Três PlantUML, níveis/nome/biblioteca corretos | REQ-C4-001 | Arquivos/includes | Parser | Automatizada | Pendente |
| CA-C4-002 | Três compilam com java -jar plantuml.jar -checkonly "docs/c4/*.puml" | REQ-C4-002 | Exit code 0 | PlantUML | Automatizada | Pendente |
| CA-C4-003 | C1/C2/C3 corretos, atuais e consistentes com HLD/código | REQ-C4-002, RES-003 | Diagramas/HLD/HEAD | Leitura + compilação | Híbrida | Pendente |
| CA-README-001 | Ferramentas e papéis documentados | REQ-README-001 | README | Leitura | Manual | Pendente |
| CA-README-002 | Ordem do trabalho documentada | REQ-README-001 | README | Leitura | Manual | Pendente |
| CA-README-003 | 2+ prompts em blocos de código | REQ-README-002 | README | Contagem | Híbrida | Pendente |
| CA-README-004 | 2+ erros concretos, evidência e correção | REQ-README-002 | README/fontes | Leitura cruzada | Semântica | Pendente |
| CA-README-005 | Localização e ordem de leitura | REQ-README-001 | README | Leitura | Manual | Pendente |
| CA-GIT-001 | Fork/main, ancestralidade e histórico intacto | REQ-GIT-001 | Fork e Git | merge-base e inspeção | Automatizada/manual | Pendente |
| CA-GIT-002 | Nenhum arquivo fora do escopo mudou | REQ-ENT-001, RES-001/002 | Diff contra base | git diff --stat | Automatizada | Pendente |

**Contagem:** 26 critérios públicos, todos Pendente.

## 7. Regras específicas das ADRs

- Entre 8 e 16, diretamente em docs/adrs/, nome ADR-NNN-titulo-em-kebab-case.md, numeração contínua e cronológica.
- Formato MADR, uma decisão por arquivo, status apenas Proposed, Accepted, Rejected, Deprecated ou Superseded.
- Data AAAA-MM-DD sustentada por commit/rastro citado e dentro da janela da decisão.
- Evidenciar ao menos um hash e um caminho por ADR; validar hash com git cat-file -e e caminho com git log main --oneline -- <caminho>.
- Relações permitidas: supersedes, superseded by, amends, amended by, depends on e relates to, com link. Substituição/emenda recíproca; substituída como Superseded.
- Motivos, alternativas e consequências devem vir das fontes. Lacunas recebem Needs Input. Divergências são registradas com justificativa da fonte adotada.
- A regra dos 3 Es é estrutural, evidente e estável. Pelo menos quatro candidatos descartados devem aparecer no índice.
- Decisões históricas e vigentes devem ser distinguidas.
- Quantidade, nome, numeração, presença de seções e existência de hashes podem ser automatizados; decisão única, cobertura, casos não-ADR, 3 Es, Needs Input e divergências exigem julgamento e/ou lista interna.

## 8. Regras do HLD e C4

O HLD deve retratar exclusivamente o HEAD e conter: objetivo técnico, arquitetura geral, componentes, fluxo de requisição, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade e riscos. Deve incluir containers atuais, excluir tecnologias removidas, evitar especulação sobre o app mobile e linkar ADRs vigentes.

C1 representa contexto e pessoas/sistemas externos atuais. C2 representa todos os containers atuais e informa tecnologia/protocolo em cada relação. C3 representa os componentes do container da aplicação. Cada nível fica em um PlantUML com a biblioteca C4-PlantUML; os três devem compilar e ser consistentes com HLD, ADRs vigentes e código. C4 nível 4 está fora de escopo.

## 9. Fontes de evidências

| Fonte | Finalidade e informação possível | Limitações | Entregáveis | Cruzar com |
|---|---|---|---|---|
| Código-fonte | Comportamento, componentes, fluxos, dados, jobs, interfaces e estado atual | Não explica necessariamente o porquê | ADR/HLD/C4 | Git, compose, rastros |
| Histórico Git | Hashes, datas, autores, sequência, reversões e implementação | Commit pode não explicar motivo | ADR, datas e evidências | Rastros/HEAD |
| docker-compose.yml | Containers/serviços e tecnologias de desenvolvimento | Desenvolvimento não é automaticamente produção | HLD/C2/C3 | Código/postmortem |
| docs/ARQUITETURA.md | Intenção e retrato de 2019 | Documento antigo e contém planos | ADR históricas/contraste | Git/código |
| docs/postmortems/ | Incidentes, causas, operação, ações e riscos | Incidente específico; ações podem não ter sido concluídas | ADR/HLD/riscos | Git/atas |
| contexto/LEIA-ME.md | Confiabilidade dos exports | Material incompleto, memória, anexos/reações removidos | Todas | Toda fonte |
| contexto/atas/ | Decisões e alternativas discutidas | Comentários/menções podem ter sido omitidos | ADR/HLD/índice | Git/e-mail/postmortem |
| contexto/emails/ | Orientação formal da DPO e pré-condições | Anexos removidos e thread limitada | ADR/segurança HLD | Código/ata |
| contexto/slack/ | Discussões, reversões, custos e divergências | Informal, incompleto e sujeito a imprecisão | ADR/descartados/riscos | Commits/docs |

Não antecipar descobertas nem atribuir motivação sem fonte.

## 10. Restrições e escopo

Alterações permitidas: docs/adrs/, docs/HLD.md, docs/c4/ e README.md. Este planejamento está em docs/adrs/planejamento/ e não conta como ADR.

Proibido: alterar código, configuração, testes, rastros, dependências ou histórico; rebase, squash ou force push; corrigir bugs/refatorar; criar decisões novas; produzir PRD, RFC, FDD, LLD, C4 nível 4, guidelines ou manutenção automática; especular sobre o app mobile. Fontes incompletas ou erradas devem ser registradas, não corrigidas.

Neste Passo 1 não devem ser produzidos ADRs definitivas, HLD definitivo, C4 definitivo, fork, commits ou mecanismos de validação.

## 11. Dependências entre entregáveis

~~~mermaid
flowchart TD
    A[Enunciado e critérios] --> B[Inventário de fontes]
    B --> C[Investigação do código Git e rastros]
    C --> D[Mapa de candidatos]
    D --> E[Regra dos 3 Es]
    C --> F[Lacunas e divergências]
    E --> G[ADRs reconstruídas]
    F --> G
    G --> H[Status datas relações e evidências]
    H --> I[Índice timeline e grafo]
    C --> J[Estado atual no HEAD]
    J --> K[HLD]
    H --> K
    K --> L[C1 C2 e C3]
    G --> L
    C --> M[Prompts e erros reais da IA]
    M --> N[README do processo]
    I --> O[Validação integrada]
    K --> O
    L --> O
    N --> O
    O --> P[Publicação do fork na main]
~~~

Sequência crítica: fontes antes das decisões; decisões antes de status/relacionamentos; ADRs antes do índice; HEAD antes do HLD; ADRs vigentes antes dos links; arquitetura antes dos C4; registro de prompts/erros desde o início; validação integrada antes da publicação.

## 12. Matriz de riscos

| ID | Risco | Prob. | Impacto | Mitigação | Critérios |
|---|---|---:|---:|---|---|
| RSK-001 | Alucinação sobre motivo/alternativa/consequência | Alta | Alto | Exigir fonte; Needs Input | ADR-009/010, README-004 |
| RSK-002 | Motivo plausível sem evidência | Alta | Alto | Separar fato/inferência | ADR-004/009/010 |
| RSK-003 | Hash inexistente | Média | Crítico | git cat-file -e | ADR-004 |
| RSK-004 | Caminho inventado | Média | Crítico | git log main --oneline -- caminho | ADR-004 |
| RSK-005 | Data fora da janela | Média | Alto | Cruzar Git/rastros/lista | ADR-005 |
| RSK-006 | Decisão omitida | Média | Alto | Inventário por período e fonte | ADR-006 |
| RSK-007 | Caso não-ADR virando ADR | Média | Alto | Regra dos 3 Es e índice | ADR-003/007 |
| RSK-008 | Relação incorreta/unilateral | Média | Alto | Fontes e reciprocidade | ADR-008/IDX-002 |
| RSK-009 | Divergência ignorada | Alta | Alto | Registro e justificativa | ADR-010 |
| RSK-010 | Needs Input ausente | Alta | Alto | Revisão contra fontes | ADR-009 |
| RSK-011 | Histórico confundido com atual | Alta | Crítico | Separar timeline/HLD/C4; validar HEAD | HLD-002/C4-003 |
| RSK-012 | PlantUML não compila | Média | Alto | -checkonly cedo | C4-001/002 |
| RSK-013 | Mermaid não renderiza/diverge | Média | Alto | Sintaxe GitHub e comparação | IDX-002 |
| RSK-014 | README sem erros reais de IA | Alta | Alto | Diário contínuo | README-003/004 |
| RSK-015 | Mudança fora do escopo | Média | Crítico | Diff contra base | GIT-002 |
| RSK-016 | Perda do histórico | Baixa | Crítico | Clone completo e merge-base | GIT-001 |
| RSK-017 | Container omitido ou tecnologia removida como atual | Média | Alto | Cruzar compose, código e Git | HLD-002/C4-003 |
| RSK-018 | Especulação sobre app mobile | Média | Alto | Documentar apenas cliente observado | HLD-002/C4-003 |
| RSK-019 | Lista interna tratada como conhecida | Alta | Alto | Declarar limitação | ADR-003/005..010 |

## 13. Fluxo oficial do avaliador

| Passo | Avaliação | Artefatos | Comandos/evidências | Reprovação |
|---|---|---|---|---|
| 1 | Fork completo e restrições | Fork/main/base | git merge-base --is-ancestor <commit-do-base> main; git diff --stat <commit-do-base> main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md' | Clone raso, base não ancestral ou mudança fora do escopo |
| 2 | ADRs: quantidade/nome/continuidade | docs/adrs/ADR-*.md | Listagem e datas | Faixa, nome, buraco ou ordem inválidos |
| 3 | ADRs: metadados/seções/data/evidências | ADRs/Git | git cat-file -e <hash>; git log main --oneline -- <caminho> | Hash/caminho inválido ou conteúdo ausente |
| 4 | Cobertura/julgamento | ADRs/fontes/lista interna | Cruzamento de cobertura, não-ADR, relações, Needs Input e divergências | Cobertura insuficiente/especulação |
| 5 | Índice/Mermaid | docs/adrs/README.md | Abrir no GitHub e comparar grafo/metadados | Lista/grafo incoerentes ou poucos descartados |
| 6 | HLD atual | docs/HLD.md/HEAD | Leitura contra estado atual | Componente ausente, removido como atual ou link faltante |
| 7 | C4 | docs/c4/*.puml | java -jar plantuml.jar -checkonly "docs/c4/*.puml" | Falha, nível errado ou estado incorreto |
| 8 | README | README.md | Leitura manual | Ferramentas, ordem, prompts, erros ou navegação ausentes |

Uma ADR com hash inexistente ou caminho inventado reprova o critério de evidências.

## 14. Lacunas e ambiguidades

**A descobrir:** correspondência com a lista interna; janela de cada decisão; relações sustentadas; componentes atuais; motivos/alternativas disponíveis; planos de 2019 implementados, abandonados ou nunca realizados.

**Indisponível:** lista interna; discussões em calls/DMs/ferramentas canceladas; anexos, reações, assinaturas e comentários removidos; motivações sem rastro; interior do app mobile.

**Metodológico:** limite de cada ADR; metadados MADR; representação de relações no Mermaid; candidatos descartados; ferramentas de validação.

Não é possível comprovar integralmente pelo brief público a cobertura, casos não-ADR, janelas, relações, divergências esperadas e todo o estado atual que será cruzado. A limitação deve permanecer explícita.

## 15. Checklist de conclusão

- [x] Enunciado e contexto lidos.
- [x] Entregáveis, requisitos e critérios catalogados.
- [x] Critérios associados e iniciados como Pendente.
- [x] Regras de ADR, HLD e C4 consolidadas.
- [x] Fontes e limitações catalogadas.
- [x] Restrições e exclusões registradas.
- [x] Dependências em Mermaid.
- [x] Riscos com mitigação.
- [x] Oito passos do avaliador e comandos preservados.
- [x] Lacunas e dependências da lista interna explicitadas.
- [x] Nenhum ADR/HLD/C4 definitivo produzido.
- [x] Código, testes, configuração, rastros e histórico preservados.
- [x] Fork, commit e publicação não realizados.

**Status:** CONCLUÍDO.

**Pendências:** investigação detalhada; identificação/classificação das decisões; ADRs; índice; HLD; C4; registro real de prompts/erros; validação e publicação.
