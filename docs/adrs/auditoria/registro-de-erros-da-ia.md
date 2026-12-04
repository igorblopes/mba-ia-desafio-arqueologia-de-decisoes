# Registro de erros da IA

## Correção posterior aos Passos 24–28

| Erro ID | Evidência refutadora | Correção | Situação |
|---|---|---|---|
| ERRO-007 | Auditorias afirmavam 9 relações completas, mas ADR-007 declara relação com ADR-003 ausente do grafo; HLD também omitia link ADR-008 | Grafo corrigido para 10 relações, link do HLD incluído, comparação automatizada de todas as relações e links; veja revalidacao-dos-gaps.md | Corrigido |

Nenhum erro real de investigação foi identificado nesta etapa. As afirmações foram conferidas contra caminhos e linhas das fontes. Não fabricar ocorrências.

No Passo 6, a contagem de 163 commits, a ancestralidade do BASE_COMMIT e a ausência de merge commits foram conferidas diretamente no repositório. A classificação temática permanece explicitamente preliminar e não é tratada como decisão confirmada.

No Passo 7, hashes, caminhos e estados históricos das 13 fichas foram conferidos por comandos Git e leitura dos conteúdos recuperados. Nenhum erro real de investigação foi identificado; não houve revisão humana simulada, execução de migrations históricas ou fabricação de consequências.

| Erro ID | Data | Agente | Sessão | Afirmação | Evidência refutadora | Correção | Impacto | Situação |
|---|---|---|---|---|---|---|---|---|
| ERRO-001 | 2026-12-04 | Codex / registro operacional | SES-008 | Estado anterior informava 87 evidências | Contagem direta do catálogo: 3 DOC + 4 ATA + 19 SLACK + 2 EMAIL + 3 PM + 21 GIT + 38 COD = 90 | Corrigidos estado, catálogo consolidado e relatório; evidências preservadas | Baixo; indicador de progresso | Corrigido |
| ERRO-002 | 2026-12-04 | Codex / classificação de relações | SES-010 | REL-003 apontava DEC-CAND-010 como dependente de DEC-CAND-009 | E-mail DPO e ata registram criptografia/conversão como pré-condição da unificação; datas 2022-05-10 antes de 2022-05-20 | Direção corrigida para DEC-CAND-009 `depends on` DEC-CAND-010 em relações, matriz, grafo e metadados | Médio; evita relação causal invertida | Corrigido |

No Passo 9, nenhuma nova classificação incorreta ou erro factual foi identificado após a auditoria adversarial. Os quatro descartes são julgamentos metodológicos fundamentados, não erros da IA.

No Passo 10, ERRO-002 corrigiu a direção de uma relação de dependência: a unificação depende da criptografia/conversão, não o inverso. A correção foi propagada para relacionamentos, matriz, grafo, metadados e ciclos de vida.

No Passo 11, nenhuma nova ocorrência foi identificada após a revisão preliminar. A auditoria epistemológica completa permanece reservada ao Passo 12.

| ERRO-003 | 2026-12-04 | Codex / redação de ADR | SES-012 | ADR-011 dizia que o fallback “reduz a dependência de um único canal” | O código demonstra tentativa sequencial de outro canal, mas não mede redução de dependência ou entrega | Redação corrigida para consequência diretamente demonstrável; ficha e relatório atualizados | Baixo; precisão semântica | Corrigido |
| ERRO-004 | 2026-12-04 | Codex / consolidação do grafo | SES-014 | A matriz/grafo preliminar contabilizava 7 relações conceituais e omitia `relates to` entre ADR-001/ADR-002 e ADR-009/ADR-010 | As duas relações constam nos metadados e no corpo das ADRs | Matriz, grafo, índice e transferência corrigidos para 9 relações conceituais e 17 declarações textuais | Médio; completude da rastreabilidade relacional | Corrigido |
| ERRO-005 | 2026-12-04 | Codex / redação do HLD | SES-017 | O rótulo `ADR-007` no HLD apontava para o arquivo da ADR-008 | Comparação direta do link com o inventário final das ADRs | Link corrigido para `ADR-007-infraestrutura-distribuida.md` e links revalidados | Baixo; navegação/rastreabilidade documental | Corrigido |

## Passo 18

Nenhum novo erro de investigação foi identificado. Uma tentativa inicial de renderização remota usou uma URL PlantUML mal codificada e retornou a mensagem do servidor; ela foi reconhecida como falha de ferramenta, descartada como evidência e substituída por renderização via endpoint POST do Kroki. O PNG válido foi inspecionado visualmente.

## Passo 19

Nenhum erro real de investigação foi identificado. A classificação do S3 como container C4 foi mantida porque o serviço S3Mock está explicitamente no Compose e no HLD; a ressalva sobre produção desconhecida foi registrada em divergências e Needs Input. Não foram criados containers para jobs, classes ou volumes.

## Passo 20

Nenhum erro real de investigação foi identificado. A revisão adversarial confirmou que o C3 não fragmenta controllers, models, jobs ou bibliotecas em componentes artificiais e não inclui responsabilidades exclusivas do worker/scheduler como componentes internos.

## Passo 21

| Erro ID | Data | Sessão | Afirmação | Evidência refutadora | Correção | Impacto | Situação |
|---|---|---|---|---|---|---|---|
| ERRO-006 | 2026-12-04 | SES-021 | C2 colocava S3 dentro da fronteira Horalis | C1, C3 e HLD tratam S3 como dependência externa/ownership desconhecido | Alterado `ContainerDb` para `ContainerDb_Ext`; catálogo, matriz, relatório e continuidade atualizados; diagramas re-renderizados | Médio; consistência de fronteira entre níveis | Corrigido |
