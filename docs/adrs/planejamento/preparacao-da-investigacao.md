# Preparação da investigação

## Objetivo

Transformar a metodologia do Passo 3 em recursos portáteis para agentes e sessões futuras, sem iniciar a investigação arqueológica.

## Estrutura criada

- agentes/: instruções compartilhadas, contexto persistente e nove papéis especializados.
- prompts/: onze prompts reutilizáveis.
- templates/: ADR, evidência, evento, decisão candidata, divergência, Needs Input, descartado, sessão, erro, transferência e HLD.
- investigacao/: inventário, timeline, candidatos, descartados, divergências, Needs Input, relações e estado.
- evidencias/: catálogo e matriz de rastreabilidade.
- auditoria/: sessões, prompts, erros e checklist.

## Agentes e responsabilidades

Orquestrador coordena; investigador documental trabalha em rastros; investigador Git em cronologia; investigador de código em estados; analista de evidências em triangulação; analista arquitetural nos 3 Es e ciclo; redator nas ADRs; arquiteto HLD/C4 no HEAD; auditor na revisão adversarial.

## Contexto e governança

Todos consultam instrucoes-compartilhadas.md, contexto-do-projeto.md, metodologia e estado da investigação. O brief tem precedência. O BASE_COMMIT é 683762ff17c93179b597bb06c703a80d82d82d06. Agentes não são fontes independentes e não podem alterar código, histórico ou rastros.

## Prompts e templates

Prompts usam variáveis substituíveis e exigem fontes, classificação epistemológica, limitações e pendências. Templates preservam trechos originais, hash/caminho, Needs Input, divergências, regra dos 3 Es e transferência de contexto. O template ADR mantém status e relações oficiais.

## Registros inicializados

Os registros foram criados com cabeçalhos e tabelas vazias. Não foram fabricadas evidências, decisões, divergências, lacunas, prompts executados ou erros da IA. O inventário contém somente disponibilidades verificadas nos Passos 1 e 2.

## Validação operacional

- Caminhos permanecem dentro de docs/adrs/.
- Identificadores EV-*, AF-*, DEC-CAND-*, DIV-*, NI-*, SES-*, PROMPT-* e ERR-IA-* são compatíveis com a metodologia.
- Recursos são Markdown portáteis e não dependem de uma ferramenta específica.
- Nenhum FDD, ADR definitiva, HLD ou C4 definitivo foi produzido.
- Não foi realizada investigação aprofundada dos rastros.
- O plugin do curso não foi inspecionado nesta etapa; sua utilização é opcional e não foi afirmada.
- O registro de erros da IA permanece sem ocorrências reais.

## Limitações e pendências

A validação PlantUML continua pendente por ausência de Java, conforme Passo 2. A investigação dos rastros, cronologia, candidatos, ADRs, HLD e C4 permanece para os próximos passos.

## Checklist

- [x] Artefatos anteriores revisados.
- [x] Estrutura operacional criada.
- [x] Instruções compartilhadas e contexto persistente preparados.
- [x] Nove agentes definidos.
- [x] Onze prompts preparados.
- [x] Templates documentais preparados.
- [x] Registros inicializados sem conteúdo fictício.
- [x] Rastreabilidade e transferência de contexto definidas.
- [x] Checklist operacional criado.
- [x] Nenhuma investigação aprofundada antecipada.
- [x] Nenhum artefato fora de docs/adrs/ criado.
- [ ] Verificação PlantUML executada; pendente por Java ausente.
- [ ] Investigação arqueológica iniciada; reservada ao Passo 5.

**Status da preparação:** CONCLUÍDO.

**Próxima etapa autorizada:** inventário e análise dos rastros documentais.
