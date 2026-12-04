# Needs Input preliminar

As lacunas abaixo ainda dependem de Git/código; não são todas Needs Input definitivos.

| ID | Candidato | Informação desconhecida | Fontes | Próxima investigação | Impacto | Situação |
|---|---|---|---|---|---|---|
| NI-001 | DEC-CAND-001 | Vigência do monólito/Blade no HEAD e commits da decisão | Ata, arquitetura, Slack | Git/HEAD | ADR/HLD | Pendente |
| NI-002 | DEC-CAND-002 | Implementação integral dos detalhes de schema, comandos e middleware | Arquitetura, ata, Slack | Git/código | ADR | Pendente |
| NI-003 | DEC-CAND-003 | Implementação e vigência da fila Redis/worker | Slack, postmortem, arquitetura | Git/HEAD | ADR/HLD | Pendente |
| NI-004 | DEC-CAND-009 | Conclusão da migração e conversão de todos os dados | Ata, e-mail, Slack | Git/código/testes | ADR/HLD | Pendente |
| NI-005 | DEC-CAND-010 | Conversão antes da unificação em todos os schemas | E-mail, ata | Git/código | ADR | Pendente |
| NI-006 | DEC-CAND-011 | Elegibilidade do experimento como candidato descartado | Slack | Git/reverts | Índice | Pendente |
| NI-007 | DEC-CAND-012 | Vigência do WhatsApp e detalhes no HEAD | Slack | Git/HEAD | ADR/HLD | Pendente |
| NI-008 | DEC-CAND-014 | Se entrypoint é decisão arquitetural ou automação operacional | Slack | Git/configuração | ADR/fora de escopo | Pendente |
| NI-009 | Geral | Conteúdo de calls, DMs, threads e ferramentas canceladas | LEIA-ME | Sem fonte local conhecida | Todas | Limitação confirmada |

| NI-010 | DEC-CAND-009/010 | Execução real e completude da cópia/conversão em produção | Código/comandos | Evidência operacional externa ou logs de execução | ADR/HLD | Pendente |
| NI-011 | DEC-CAND-007/008 | Ambiente AWS/bucket real e execução da migração de 41 mil arquivos | Código e Slack | Infraestrutura/logs não presentes no repositório | ADR/HLD | Pendente |
| NI-012 | DEC-CAND-012/013 | Respostas dos provedores, retries e comportamento de entrega externa | Código | Observabilidade/provedor/testes de integração | ADR | Pendente |
| NI-013 | DEC-CAND-014 | Uso do entrypoint em produção e política para migrations/seed | Código/Compose | Configuração de deploy | Fora de escopo histórico local | Pendente |

## Limitações operacionais do Passo 18

| ID | Informação desconhecida | Evidência do bloqueio | Próxima ação | Situação |
|---|---|---|---|---|
| NI-014 | Execução local de `java -jar plantuml.jar -tsvg docs/c4/horalis-c1.puml` | Java ausente no ambiente | Executar em ambiente com Java/PlantUML | Bloqueada operacionalmente |
| NI-015 | Validação por Docker PlantUML | daemon Docker indisponível | Reexecutar quando o daemon estiver disponível | Bloqueada operacionalmente |

| NI-016 | Topologia e ownership produtivo do S3 | Apenas Compose/S3Mock está versionado | Confirmar ambiente de implantação | Pendente |
| NI-017 | Configuração efetiva dos provedores de mensagens | `.env.example` usa drivers `log` | Confirmar configuração e observabilidade externa | Pendente |

| NI-018 | Granularidade interna além dos dez agrupamentos C4 | Código permite detalhes adicionais, mas não há decisão formal de módulos | Validar continuidade no Passo 21 sem transformar C3 em LLD | Pendente |

| NI-019 | Execução local da validação integrada PlantUML | Java ausente e Docker sem daemon | Reexecutar C1/C2/C3 individual e globalmente em ambiente habilitado | Bloqueada operacionalmente |

## Resultado da auditoria epistemológica — Passo 12

Os 12 Needs Input definitivos foram revisados contra as ADRs e suas fichas: todos permanecem legítimos. Nenhum foi resolvido, removido ou criado durante a auditoria; a ausência de confirmação operacional continua explicitamente registrada.

## Needs Input confirmados no HEAD — Passo 15

A inspeção estática confirmou como desconhecidos: topologia e uso em produção, autoscaling/HA, configuração real de S3/WhatsApp/Twilio/Sentry, execução de migrações, expiração efetiva de tokens, enforcement de papéis, consumidor mobile e métricas/tracing operacionais. Essas lacunas não foram preenchidas por inferência.
