# Matriz de validação arquitetural integrada — Passo 21

| Gate | Resultado inicial | Correção/análise | Resultado final |
|---|---|---|---|
| VI01 Referência arquitetural comum | PASS | Baseline/hashes registrados | PASS |
| VI02 Entregáveis oficiais | PASS | 4 arquivos confirmados | PASS |
| VI03 Identidade/nomenclatura | PASS | Aliases comparados | PASS |
| VI04 Fronteiras | FAIL | S3 removido da fronteira C2 | PASS |
| VI05 Atores/externos | PASS | Projeção C1→C2→C3 conferida | PASS |
| VI06 Containers | PASS | 7 confirmados no HLD/C2 | PASS |
| VI07 Componentes | PASS | 10 confirmados no código/C3 | PASS |
| VI08 C1→C2 | FAIL | S3 alinhado como externo | PASS |
| VI09 C2→C3 | PASS | `app` expandido exclusivamente | PASS |
| VI10 C1→C3 | PASS | Atores/provedores projetados | PASS |
| VI11 HLD→C4 | PASS | 10 seções comparadas | PASS |
| VI12 Responsabilidades | PASS | Fluxos comparados ao código | PASS |
| VI13 Tecnologias | PASS | Compose/config/Composer conferidos | PASS |
| VI14 Protocolos | PASS | HTTP, FastCGI, PDO, Redis, S3, Graph/Twilio | PASS |
| VI15 Dependências/direções | PASS | 26 relações C3 e relações C2 revisadas | PASS |
| VI16 Fluxos | PASS | Web, API, lembretes, anexos, status | PASS |
| VI17 Persistência/interfaces | PASS | PostgreSQL, Redis, S3 e rotas | PASS |
| VI18 Segurança/escalabilidade/observabilidade | PASS | Limitações preservadas | PASS |
| VI19 Riscos | PASS | Nenhuma garantia indevida | PASS |
| VI20 ADRs vigentes | PASS | ADR-002 excluída; ADRs aplicáveis conferidas | PASS |
| VI21 Histórico obsoleto | PASS | Schema por clínica/Meili não aparecem | PASS |
| VI22 Evidências | PASS | EV-HEAD-001..030 e matrizes | PASS |
| VI23 Sintaxe individual | BLOCKED | Java ausente; render remoto 200 | BLOCKED local / PASS remoto |
| VI24 Validação global/reprodução | BLOCKED | Java/Docker indisponíveis; Kroki processou os 3 | BLOCKED local / PASS remoto |
| VI25 Renderização/inspeção | PASS remoto | C1/C2/C3 renderizados; C2/C3 inspecionados nesta auditoria | PASS remoto |
| VI26 Correções/regressão | PASS | C2 corrigido e C1/C2/C3 re-renderizados | PASS |
| VI27 Integridade Git | PASS | Ancestralidade, diff fora de docs e status conferidos | PASS |
| VI28 Encerramento Entrega 5 | BLOCKED | Validação local obrigatória pendente | INCOMPLETO |

## Indicadores

| Indicador | Resultado |
|---|---:|
| Seções HLD revisadas | 10/10 |
| Containers confirmados/representados | 7/7 |
| Componentes confirmados/representados | 10/10 |
| Relações C3 conferidas | 26/26 |
| Evidências HEAD reutilizadas | 30 |
| Diagramas renderizados remotamente | 3/3 |
| Não conformidades semânticas corrigidas | 1 |
| Código/configuração alterado | 0 arquivos |
