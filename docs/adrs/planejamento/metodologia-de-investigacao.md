# Metodologia de investigação arqueológica

> Protocolo do Passo 3 para investigação orientada por evidências. Não registra decisões arquiteturais do Horalis e não substitui as fontes originais.

## 1. Objetivo da metodologia

Definir um processo sistemático, reproduzível e auditável para reconstruir decisões arquiteturais históricas da Horalis e, posteriormente, descrever o estado atual no HEAD.

O protocolo separa:

- investigação histórica de descrição da arquitetura atual;
- evidência da interpretação;
- hipótese de conclusão;
- conteúdo produzido pela IA de fonte primária;
- decisões metodológicas internas de critérios oficiais do desafio.

Entradas obrigatórias:

- docs/adrs/planejamento/analise-do-brief.md;
- docs/adrs/planejamento/preparacao-do-ambiente.md;
- README.md original;
- BASE_COMMIT 683762ff17c93179b597bb06c703a80d82d82d06;
- código, histórico Git e rastros documentais disponíveis.

Saída desta etapa: este protocolo. A coleta operacional, prompts especializados e registros de investigação ficam para o Passo 4.

## 2. Princípios fundamentais

1. Nenhuma afirmação histórica será apresentada como fato sem evidência verificável.
2. Uma implementação não comprova isoladamente sua motivação.
3. Uma discussão não comprova isoladamente que a decisão foi implementada.
4. Ausência de evidência não prova que discussão ou decisão nunca ocorreu.
5. Práticas arquiteturais comuns não são evidência sobre a Horalis.
6. O HEAD não representa necessariamente estados anteriores.
7. Fontes contraditórias serão preservadas e investigadas.
8. Informação desconhecida não será preenchida artificialmente.
9. Toda conclusão será rastreável às fontes.
10. Toda afirmação relevante da IA será passível de revisão humana.
11. A fonte original será separada da interpretação do investigador.
12. A investigação poderá concluir que uma decisão é comprovada mesmo quando seu motivo continua desconhecido.
13. Não haverá hierarquia absoluta de fontes: a adequação depende da pergunta investigada.
14. Nenhuma decisão nova será criada; apenas decisões existentes serão reconstruídas.
15. O estado atual será comprovado principalmente pelo código no HEAD e pelas configurações observáveis.

### 2.1 Vocabulário epistemológico

| Classe | Significado | Uso |
|---|---|---|
| Evidência direta | A fonte declara ou demonstra explicitamente a informação | Pode sustentar afirmação factual limitada |
| Evidência corroborada | Fontes independentes ou complementares sustentam a mesma informação | Pode sustentar conclusão consolidada |
| Interpretação técnica | Significado técnico atribuído ao trecho observado | Deve permanecer separado do original |
| Inferência técnica | Dedução compatível com evidências, mas não declarada | Deve ser identificada e limitada |
| Hipótese | Explicação possível ainda não comprovada | Orienta investigação; não vira fato |
| Divergência | Fontes afirmam coisas conflitantes | Deve ser registrada e resolvida ou mantida aberta |
| Needs Input | Fontes disponíveis não permitem determinar a informação | Permanece explícito, com o que falta saber |
| Refutada | Evidência suficiente contradiz a afirmação | Retirar da conclusão, preservando o registro |

A classificação epistemológica não se confunde com status de ADR.

## 3. Fluxo metodológico

### Fase 0 — Preparação

Entrada: Passos 1 e 2, BASE_COMMIT e checkout íntegro.

Atividades: confirmar escopo, fontes, remotes, integridade e limitações.

Saída: baseline validada.

Avanço: fontes acessíveis e histórico preservado.

Retorno: se uma fonte ou referência Git estiver indisponível, corrigir a preparação antes de investigar.

### Fase 1 — Orientação pelas fontes

Entrada: contexto/LEIA-ME.md e inventário de fontes.

Atividades: ler o guia de confiabilidade, listar rastros, registrar datas de exportação e distinguir data do export da data do evento.

Saída: catálogo de fontes e limitações.

Avanço: cada fonte tem finalidade, caminho e restrições registrados.

### Fase 2 — Rastros documentais

Entrada: docs/ARQUITETURA.md, docs/postmortems/, contexto/atas/, contexto/emails/ e contexto/slack/.

Atividades: localizar afirmações sobre contexto, alternativas, motivos, decisões, consequências e divergências; registrar somente trechos e referências, sem fechar narrativas.

Saída: evidências documentais preliminares.

Avanço: cada trecho tem origem e localização.

### Fase 3 — Cronologia Git

Entrada: histórico completo até BASE_COMMIT.

Atividades: produzir timeline de commits, identificar mudanças relevantes, reversões, upgrades, introduções e remoções.

Saída: eventos Git candidatos.

Avanço: cada evento tem hash, data, autor, mensagem e caminhos.

### Fase 4 — Engenharia reversa histórica

Entrada: eventos Git e evidências documentais.

Atividades: comparar estado anterior, mudança e estado posterior; investigar componentes, dependências e comportamento afetado.

Saída: evidências técnicas e candidatos a decisão.

Avanço: implementação, limites e continuidade estão descritos sem atribuir motivo não comprovado.

### Fase 5 — Cruzamento e revisão

Entrada: evidências técnicas e documentais.

Atividades: triangular contexto, decisão, implementação, consequências, cronologia e ciclo de vida; registrar divergências e Needs Input.

Saída: afirmações classificadas e matriz de rastreabilidade.

Retorno: voltar às fases 2–4 quando uma afirmação não tiver fonte suficiente ou houver contradição não investigada.

### Fase 6 — Classificação de candidatos

Entrada: candidatos e evidências.

Atividades: aplicar a regra dos 3 Es, separar decisões de correções/refatorações/experimentos e registrar descartados.

Saída: candidatos aprovados, descartados e pendentes.

Avanço: cada classificação possui justificativa individualizada.

### Fase 7 — Ciclo de vida e relações

Entrada: candidatos aprovados e cronologia.

Atividades: investigar Proposed, Accepted, Rejected, Deprecated e Superseded; avaliar supersedes, superseded by, amends, amended by, depends on e relates to.

Saída: estado histórico e atual de cada decisão, ainda sem numeração definitiva.

Avanço: datas, status e relações são sustentáveis.

### Fase 8 — Consolidação de ADRs

Entrada: candidatos aprovados, evidências e matriz.

Atividades: ordenar cronologicamente, numerar sem buracos, redigir MADR, incluir evidências, Needs Input e divergências.

Saída: ADRs definitivas e índice.

Avanço: critérios do Passo 1 podem ser auditados.

### Fase 9 — Estado atual

Entrada: HEAD, configurações e ADRs vigentes.

Atividades: investigar componentes, containers, fluxos, interfaces, dados, segurança, observabilidade, escalabilidade e riscos atuais.

Saída: base factual para HLD e C1/C2/C3.

Avanço: nenhum mecanismo removido é tratado como atual.

### Fase 10 — HLD, C4 e auditoria

Entrada: arquitetura atual e ADRs vigentes.

Atividades: elaborar HLD, diagramas, compilar C4 e auditar coerência, evidências, links e restrições.

Saída: entrega validada.

~~~mermaid
flowchart TD
    A[Passos 1 e 2] --> B[Baseline e fontes]
    B --> C[LEIA-ME e catálogo de rastros]
    C --> D[Documentos históricos]
    B --> E[Cronologia Git]
    D --> F[Evidências documentais]
    E --> G[Eventos e diffs]
    F --> H[Cruzamento]
    G --> H
    H --> I{Lacuna ou divergência?}
    I -- Sim --> J[Investigação complementar]
    J --> D
    J --> E
    I -- Não --> K[Afirmações classificadas]
    K --> L[Regra dos 3 Es]
    L --> M{Candidato elegível?}
    M -- Pendente --> J
    M -- Não --> N[Descartado com justificativa]
    M -- Sim --> O[Ciclo de vida e relações]
    O --> P[ADRs e índice]
    B --> Q[Investigação do HEAD]
    P --> Q
    Q --> R[HLD e C1 C2 C3]
    P --> S[Auditoria de consistência]
    R --> S
    S --> T{Falha?}
    T -- Sim --> J
    T -- Não --> U[Conclusão e publicação]
~~~

## 4. Classificação das fontes

Não existe hierarquia absoluta. A fonte deve ser escolhida conforme a afirmação.

| Categoria | Fonte | Pode comprovar | Não comprova isoladamente | Localização/referência | Cruzamento |
|---|---|---|---|---|---|
| Git | Commits, mensagens e diffs | Mudança, autoria, ordem e datas Git | Motivo real | hash, mensagem, diff | Rastros e código |
| Código histórico | Arquivo em commit anterior | Estado implementado | Intenção ou aceitação | hash:path, diff | Commit e documentos |
| Código atual | Arquivos do HEAD | Arquitetura vigente observável | Motivo histórico | caminho, símbolo, linha | Configuração e ADR |
| Documentação histórica | docs/ARQUITETURA.md | Intenção descrita em 2019 | Vigência atual | seção e caminho | Git/HEAD |
| Incidentes | docs/postmortems/ | Impactos, causas registradas e ações | Implementação de toda ação | seção/tabela | Commits/atas |
| Discussões | Atas, e-mails e Slack | Motivos, alternativas e divergências declaradas | Implementação efetiva | arquivo, data, mensagem | Git/código |
| Configuração | Compose, dependências e configs | Tecnologias e mecanismos configurados | Uso efetivo em todos os ambientes | arquivo, chave, serviço | Código/Git |
| Testes | tests/ e histórico | Comportamentos esperados e garantias exercitadas | Motivação histórica | arquivo/teste/commit | Código e rastros |

## 5. Protocolo de coleta de evidências

Cada evidência será registrada individualmente com identificador único:

- EV-GIT-XXX
- EV-COD-XXX
- EV-DOC-XXX
- EV-ATA-XXX
- EV-EMAIL-XXX
- EV-SLACK-XXX
- EV-PM-XXX

Modelo:

| Campo | Regra |
|---|---|
| Identificador | Único e estável |
| Tipo | Categoria EV correspondente |
| Data da fonte | Data registrada no material |
| Data do evento | Data do acontecimento, se conhecida |
| Origem | Arquivo, commit ou rastro |
| Hash | Completo, quando aplicável |
| Caminho | Exato e validável |
| Localização | Linha, seção, mensagem ou trecho |
| Trecho original | Transcrição curta e fiel |
| Interpretação | Significado técnico separado |
| Limitações | O que não pode ser concluído |
| Candidatos associados | DEC-CAND-XXX provisórios |
| Situação | Encontrada, verificada, corroborada, divergente, refutada ou pendente |

Para arquivo histórico, registrar hash e caminho. Nunca usar texto produzido pela IA como fonte primária.

## 6. Classificação epistemológica e transições

Regras de transição:

1. Todo achado começa como evidência encontrada, ainda não como conclusão.
2. Evidência direta pode virar afirmação factual limitada após validar origem e contexto.
3. Evidências complementares podem elevar uma afirmação a corroborada.
4. Inferência deve permanecer marcada como inferência.
5. Hipótese só pode orientar busca; não fundamenta ADR.
6. Divergência exige registro das versões conflitantes.
7. Needs Input é aplicado após busca razoável documentada.
8. Refutada remove a afirmação da conclusão, mas preserva seu histórico.
9. Repetição por várias IAs não aumenta a confiabilidade.
10. Uma inferência sobre implementação não vira motivação histórica automaticamente.

## 7. Investigação do histórico Git

BASE_COMMIT: 683762ff17c93179b597bb06c703a80d82d82d06.

### 7.1 Técnicas

| Técnica | Comando | Uso | Limitação |
|---|---|---|---|
| Cronologia | git log --reverse --format="%H %aI %cI %an %s" "$BASE_COMMIT" | Timeline completa | Mensagem pode ser superficial |
| Grafo | git log --graph --oneline --decorate "$BASE_COMMIT" | Relações e merges | Não explica motivação |
| Commit | git show <hash>; git show --stat <hash>; git show --name-status <hash> | Conteúdo e arquivos afetados | Pode ser incremental |
| Arquivo | git log "$BASE_COMMIT" --follow -- <caminho> | Evolução e renomeações | Follow tem limitações |
| String | git log "$BASE_COMMIT" -S "<expressao>" -- <caminho>; git log "$BASE_COMMIT" -G "<expressao-regular>" -- <caminho> | Introdução/remoção | Resultado depende do padrão |
| Versão | git show <hash>:<caminho> | Recuperar estado histórico | Caminho pode ter sido renomeado |
| Comparação | git diff <anterior> <posterior> -- <caminho> | Estado anterior/posterior | Não prova intenção |
| Origem | git blame <hash> -- <caminho> | Linha e commit de origem | Linha pode ter sido movida |
| Árvore | git ls-tree -r <hash> | Estrutura histórica | Não explica uso |
| Validação | git cat-file -e "<hash>^{commit}"; git log main --oneline -- <caminho> | Existência de evidência | Não prova pertinência |

### 7.2 Casos especiais

- Renomeações: usar log com follow, name-status e comparação dos caminhos anterior/posterior.
- Exclusões: localizar último commit e recuperar a versão com show.
- Mudanças distribuídas: agrupar por componente e sequência, sem atribuir uma única decisão sem evidência.
- Merges: examinar pais, diff combinado e commits incorporados.
- Incrementos: tratar o primeiro commit como início de implementação e os seguintes como refinamentos, salvo evidência contrária.
- Reversões: investigar introdução, revert e estado final; não tratá-las automaticamente como rejeição.
- Substituições: procurar tecnologia antiga, nova, período de coexistência e decisão explícita.
- Datas: registrar autoria e commit separadamente; a data de ADR deve seguir a fonte citada e a janela exigida.

Não usar checkout destrutivo, reset ou alteração da árvore de trabalho para consultar estados.

## 8. Engenharia reversa

Para cada mudança candidata, investigar:

1. Estado anterior.
2. Mudança implementada.
3. Estado posterior.
4. Componentes afetados.
5. Dependências afetadas.
6. Comportamentos introduzidos/removidos.
7. Commits relacionados.
8. Rastros associados.
9. Continuidade ou substituição.
10. Situação no HEAD.

Dimensões de busca: módulos, dependências, persistência, autenticação, interfaces, integrações, processamento síncrono/assíncrono, filas, cache, agendamentos, infraestrutura, segurança, observabilidade, escalabilidade, isolamento e resiliência.

Essas são lentes investigativas, não afirmações de que os mecanismos existem.

## 9. Reconstrução cronológica

Cada evento receberá:

| Campo | Conteúdo |
|---|---|
| ID | EVT-XXX |
| Data | Discussão, decisão, implementação ou substituição, explicitada |
| Descrição | Acontecimento observado |
| Categoria | Git, código, documento, incidente ou discussão |
| Evidências | EV-XXX |
| Componentes | Afetados, se comprovados |
| Estado anterior/posterior | Com hashes ou referências |
| Decisão candidata | DEC-CAND-XXX |
| Lacunas | Informação ausente |

Distinguir data da discussão, decisão, primeiro registro, início e fim da implementação, substituição e exportação documental.

A data de ADR deve coincidir com commit ou rastro citado, cair na janela da decisão e ser justificada. Data de exportação em 2026 não é automaticamente data histórica.

## 10. Cruzamento das fontes

Para cada candidato, responder separadamente:

| Dimensão | Pergunta |
|---|---|
| Contexto | O que havia antes? |
| Problema | Qual necessidade foi registrada? |
| Alternativas | Quais opções foram efetivamente consideradas? |
| Motivação | Por que uma opção foi escolhida? |
| Decisão | O que foi decidido? |
| Implementação | O que entrou no código? |
| Consequências | Quais impactos foram registrados/demonstrados? |
| Cronologia | Quando ocorreram os eventos? |
| Ciclo de vida | Continua vigente? |
| Relações | Que decisões se conectam e por quê? |

Triangulação: Git/diffs identificam mudança; rastros explicam contexto; código histórico confirma implementação; eventos posteriores mostram consequências/substituições; HEAD confirma vigência.

Triangular não é fabricar narrativa. Uma decisão pode ser comprovada sem motivo comprovado.

## 11. Needs Input

Usar a marca literal Needs Input quando não for possível determinar motivo, alternativas, problema, critérios de escolha ou consequências.

Antes de usar:

1. Formular a afirmação a provar.
2. Consultar fontes relevantes.
3. Investigar commits relacionados.
4. Buscar rastros.
5. Verificar código histórico.
6. Registrar fontes consultadas.
7. Avaliar suficiência.
8. Registrar exatamente o que falta.

Não traduzir, usar como status de ADR ou empregar para esconder investigação insuficiente.

## 12. Divergências

Para cada divergência, registrar:

- DIV-XXX;
- candidato relacionado;
- afirmações conflitantes;
- fontes, datas e contexto;
- proximidade temporal;
- participação comprovada dos autores;
- evidências corroborantes e contraditórias;
- fonte adotada, se houver;
- justificativa;
- incertezas remanescentes.

Avaliar temporalidade, especificidade, natureza da fonte, contexto, participação, compatibilidade com Git e fontes independentes. Não escolher automaticamente fonte mais recente, mais antiga ou de maior senioridade. Se não houver justificativa defensável, manter divergência e Needs Input quando aplicável.

## 13. Identificação de decisões candidatas

Sinais: introdução/remoção de tecnologia, persistência, integração, organização estrutural, infraestrutura, segurança, comunicação, limites de componentes e mudanças duradouras.

Antes de classificar, distinguir:

- decisão arquitetural;
- decisão de implementação;
- correção de defeito;
- alteração operacional;
- atualização de dependência;
- refatoração localizada;
- ajuste de configuração;
- experimento temporário;
- proposta não implementada.

Usar identificadores provisórios DEC-CAND-XXX. Não numerar ADRs ainda. Não agrupar decisões independentes para reduzir quantidade, nem dividir uma decisão para atingir mínimo.

## 14. Regra dos 3 Es

| Dimensão | Pergunta | Valores |
|---|---|---|
| Estrutural | Altera estrutura, limites, mecanismos ou característica arquitetural relevante? | SIM/NÃO/INDETERMINADO |
| Evidente | Decisão e efeitos são identificáveis nas fontes? | SIM/NÃO/INDETERMINADO |
| Estável | Escolha tem relevância duradoura, não é pontual/transitória? | SIM/NÃO/INDETERMINADO |

Modelo:

| Candidato | Estrutural | Evidente | Estável | Evidências | Classificação | Justificativa |
|---|---|---|---|---|---|---|

Classificações: aprovado, descartado ou pendente de investigação complementar. Não usar pontuação arbitrária. Decisão substituída pode ser histórica e elegível. Registrar ao menos quatro descartados com evidência, sem fabricar candidatos.

## 15. Ciclo de vida e relações

| Status | Critério |
|---|---|
| Proposed | Proposta identificada sem evidência suficiente de aceitação |
| Accepted | Aceitação sustentada pelas fontes |
| Rejected | Rejeição sustentada pelas fontes |
| Deprecated | Descontinuada sem substituição formal identificada |
| Superseded | Substituída por decisão identificada |

Não tratar toda remoção como rejeição nem toda decisão substituída como nunca aceita.

Relações permitidas: supersedes, superseded by, amends, amended by, depends on e relates to.

- Supersedes: substituição integral e posterior.
- Amends: alteração parcial que preserva a decisão-base.
- Depends on: decisão exige outra para funcionar.
- Relates to: associação contextual sem dependência ou substituição.

Substituição e emenda devem ser recíprocas. A substituída deve ser Superseded. Relação temporal ou semelhança de componente, sozinha, não basta.

## 16. Modelo de rastreabilidade

Cadeia obrigatória:

Fonte original → Evidência → Afirmação → Decisão candidata → ADR → HLD/C4, quando aplicável.

| Campo | Exemplo de conteúdo |
|---|---|
| ID da afirmação | CLM-XXX |
| Afirmação | Texto verificável |
| Classificação | Evidência direta, corroborada, inferência etc. |
| Evidências | EV-XXX |
| Candidato | DEC-CAND-XXX |
| ADR | ADR-NNN, somente após consolidação |
| Artefatos | HLD/C1/C2/C3 |
| Situação | Pendente, aceita, refutada ou revisada |

A matriz deve responder qual fonte sustenta uma afirmação, quais commits fundamentam ADR, quais rastros explicam motivo, o que é desconhecido, quais divergências existem, quais candidatos foram descartados, quais decisões estão vigentes e quais artefatos dependem delas.

## 17. Verificação das afirmações da IA

Para cada afirmação relevante:

1. A fonte existe?
2. O hash é válido?
3. O caminho existe ou existiu na main?
4. O conteúdo sustenta a afirmação?
5. O contexto foi preservado?
6. A data corresponde ao evento?
7. Implementação foi confundida com motivação?
8. Hipótese foi apresentada como fato?
9. Há fonte contraditória?
10. É estado histórico ou atual?
11. A terminologia é fiel?
12. Houve extrapolação?

Agentes diferentes não são fontes independentes. Concordância de modelos, qualidade textual e citação válida não provam precisão. Revisão automatizada não deve ser descrita como humana.

Classificação da revisão: aceitar, revisar, rejeitar ou reclassificar, sempre com justificativa e evidência.

## 18. Registro de erros da IA

Categorias: hash/caminho inventado, código mal interpretado, motivo/alternativa/consequência sem fonte, cronologia/status/relação incorretos, confusão histórico-atual, divergência omitida, evidência omitida ou decisão mal classificada.

Modelo:

| Campo | Conteúdo |
|---|---|
| ID/data | ERR-XXX e data |
| Agente/prompt | Ferramenta e contexto |
| Erro | Afirmação original |
| Categoria | Tipo do erro |
| Evidência denunciadora | Fonte que demonstrou o erro |
| Correção | Alteração/reclassificação |
| Impacto | Artefatos afetados |
| Prevenção | Controle adotado |

Somente erros reais entram no registro. O registro subsidiará o README final, que exige ao menos dois erros concretos.

## 19. Arquitetura histórica e atual

### Eixo histórico

Reconstruir decisões de 2019–2025, estados passados, motivos, alternativas, consequências, ciclos de vida e substituições.

### Eixo atual

Investigar HEAD, containers, componentes, integrações, fluxos, interfaces públicas, dados, segurança, escalabilidade, observabilidade e riscos.

HLD e C1/C2/C3 representam exclusivamente o eixo atual. ADR histórica só deve aparecer como escolha atual quando houver evidência de vigência. Problemas atuais vão para riscos do HLD, não viram decisão histórica.

## 20. Controles de qualidade

| Controle | Critérios de aprovação | Retorno |
|---|---|---|
| Integridade | Fontes acessíveis, histórico preservado, referências válidas | Preparação |
| Evidências | Origem, trecho e localização registrados; interpretação separada | Coleta |
| Afirmações | Classificação, evidência e inferência explícitas | Cruzamento |
| Candidatos | Decisão individual, 3 Es, lacunas e evidências | Engenharia reversa |
| Reconstrução | Datas, motivos, divergências, Needs Input, ciclo e relações coerentes | Investigação complementar |
| Consistência | Rastreabilidade, passado/presente separados, sem afirmações soltas | Auditoria |
| IA | Cada afirmação relevante verificada; erros reais registrados | Revisão humana |

Falha em qualquer controle exige retornar à fase que produziu a informação, sem apagar o registro anterior.

## 21. Critérios de encerramento

A investigação só avança para ADRs definitivas quando:

- fontes documentais foram inventariadas e analisadas;
- histórico Git foi examinado cronologicamente;
- mudanças candidatas foram investigadas;
- evidências foram registradas;
- fontes foram cruzadas;
- divergências e lacunas foram explicitadas;
- candidatos foram avaliados pelos 3 Es;
- ciclos de vida e relações foram investigados;
- existe material suficiente para 8–16 ADRs justificadas;
- existem pelo menos quatro descartados com evidências e justificativas.

Atingir quantidade mínima não basta. Se houver menos de oito decisões válidas ou mais de dezesseis justificáveis, investigar e revisar classificação, sem fabricar ou descartar arbitrariamente. A cobertura da lista interna não pode ser comprovada antecipadamente.

## 22. Limitações metodológicas

- A lista interna do avaliador não é pública.
- Exports podem omitir calls, DMs, anexos, comentários e reações.
- Fontes podem conter memória retrospectiva e divergências.
- Git comprova mudanças melhor do que motivos.
- Código atual não prova estados históricos nem decisões vigentes por si só.
- Java estava ausente no Passo 2; isso afeta validação posterior de PlantUML, não a metodologia.
- Rastreabilidade e julgamento arquitetural não são totalmente automatizáveis.
- Este protocolo não substitui revisão humana nem autoriza inferências não sustentadas.

## 23. Checklist de conclusão

- [x] Artefatos dos Passos 1 e 2 revisados.
- [x] Princípios fundamentais definidos.
- [x] Fluxo metodológico documentado com ciclos de retorno.
- [x] Fontes classificadas por finalidade e limitação.
- [x] Protocolo de coleta definido.
- [x] Classificação epistemológica estabelecida.
- [x] Estratégia Git documentada.
- [x] Engenharia reversa definida.
- [x] Reconstrução cronológica definida.
- [x] Cruzamento de fontes documentado.
- [x] Needs Input e divergências tratados.
- [x] Identificação de candidatos e regra dos 3 Es definidas.
- [x] Ciclo de vida e relações definidos.
- [x] Matriz de rastreabilidade documentada.
- [x] Verificação e erros da IA definidos.
- [x] Separação histórico/atual explícita.
- [x] Controles de qualidade e encerramento definidos.
- [x] Limitações registradas.
- [x] Nenhuma investigação arqueológica aprofundada realizada.
- [x] Nenhuma ADR, HLD ou C4 definitivo produzido.
- [x] Nenhum template, agente ou registro operacional do Passo 4 criado.

**Status:** CONCLUÍDO.

**Próxima etapa:** preparar templates, prompts, agentes e registros operacionais no Passo 4.
