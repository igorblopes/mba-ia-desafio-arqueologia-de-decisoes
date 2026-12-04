# Matriz de afirmações contestadas — Passo 24

As contestações abaixo foram tentativas de refutação de afirmações materiais já publicadas. A existência de uma contestação não implica que a afirmação esteja errada.

| Contestação ID | Artefato | Afirmação | Hipótese de erro | Evidência original | Evidência contrária | Resultado |
|---|---|---|---|---|---|---|
| CONTEST-001 | README / catálogo | Existem 120 evidências únicas | Contagem agregada poderia duplicar IDs | Catálogo por prefixo: 3+4+19+2+3+21+38+30 | Nenhum ID duplicado encontrado na contagem normalizada | Afirmação confirmada |
| CONTEST-002 | README | Há 20 sessões e 20 prompts registrados no encerramento do Passo 24 | README poderia estar defasado em 18/18 | SES-005..SES-024; PROMPT-005..PROMPT-024 | README anterior dizia 18/18; Passo 23 já havia produzido SES/PROMPT-023 | Afirmação incorreta, corrigida |
| CONTEST-003 | Índice / ADRs | O conjunto possui 12 ADRs | Alguma candidata elegível poderia ter sido omitida do conjunto | 12 correspondências no inventário independente; quatro descartes documentados | Lista oculta e fontes privadas indisponíveis | Afirmação parcialmente sustentada |
| CONTEST-004 | ADR-002/010 | ADR-002 foi substituída por ADR-010 | Relação poderia ser apenas temporal | `tenant_id` e remoção do caminho por schema em EV-GIT-014/015 e EV-COD-005 | Nenhuma evidência de coexistência como arquitetura atual no HEAD | Afirmação confirmada |
| CONTEST-005 | ADR-007/008 | S3, worker e scheduler são elementos arquiteturais observáveis | Compose poderia ser apenas exemplo não executável | `docker-compose.yml`, Dockerfile e EV-HEAD-001 | Produção/ownership não comprovados | Afirmação parcialmente sustentada |
| CONTEST-006 | HLD/C4 | S3 é externo à fronteira Horalis | C2 poderia divergir dos outros níveis | C1, C3, HLD e `ContainerDb_Ext` no C2 | S3Mock aparece no Compose de referência | Afirmação confirmada |
| CONTEST-007 | ADR-011 | WhatsApp é canal principal com fallback SMS | Código poderia não provar entrega ou configuração efetiva | EV-GIT-018/019; EV-COD-010/032..034 | `.env.example` usa drivers `log`; entrega externa não provada | Afirmação parcialmente sustentada |
| CONTEST-008 | README / IA | Dois prompts e dois erros reais estão demonstrados | IDs poderiam ser apenas inventados | Briefs anexados recuperados; diffs e correções ERRO-001/006 | Logs privados e versão do modelo não disponíveis | Afirmação parcialmente sustentada |
| CONTEST-009 | ADRs | Datas representam datas históricas das decisões | Datas poderiam ser datas de redação das ADRs | Fontes contemporâneas e commits nas janelas indicadas | ADRs foram escritas retrospectivamente | Afirmação parcialmente sustentada |
| CONTEST-010 | README / C4 | A arquitetura atual tem sete containers e dez componentes | Componentes poderiam ser idealização documental | Código/configuração do HEAD; catálogos C4 e HLD | Granularidade além dos dez agrupamentos não é decisão formal | Afirmação parcialmente sustentada |
| CONTEST-011 | Auditorias anteriores | PlantUML local foi validado | Render remoto poderia ser confundido com validação local | HTTP 200 do Kroki e inspeção visual | Java ausente e Docker sem daemon | Afirmação incorreta se entendida como validação local; bloqueio preservado |
| CONTEST-012 | Índice / grafo | Existem nove relações conceituais | Relações poderiam estar duplicadas ou direcionadas incorretamente | Metadados recíprocos e grafo normalizado | Nenhuma relação adicional confirmada na releitura | Afirmação confirmada |

## Resultado consolidado

As correções materiais identificadas nesta matriz foram limitadas ao contador de sessões/prompts do README. As demais ressalvas já estavam explicitadas nos documentos e foram preservadas.
