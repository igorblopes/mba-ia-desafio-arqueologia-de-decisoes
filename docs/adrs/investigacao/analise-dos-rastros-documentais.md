# Análise dos rastros documentais

## 1. Objetivo e escopo

Esta etapa inventariou e leu integralmente os oito rastros documentais disponíveis, extraindo evidências, afirmações, eventos, candidatas, divergências, lacunas e pistas para Git/código. O resultado é preliminar e não reconstrói ADRs definitivas, não estabelece status final e não confirma vigência no HEAD.

Referência dos arquivos consultados: BASE_COMMIT 683762ff17c93179b597bb06c703a80d82d82d06.

## 2. Metodologia aplicada

A ordem efetiva foi:

1. contexto/LEIA-ME.md;
2. docs/ARQUITETURA.md;
3. ata de kickoff de 2019;
4. ata de multi-tenancy de 2022;
5. e-mail da DPO;
6. Slack #arquitetura;
7. Slack #geral;
8. postmortem;
9. segunda leitura orientada por referências cruzadas.

Trechos foram registrados por caminho e linha. Evidência documental comprova o que a fonte afirma, não automaticamente a implementação ou a motivação histórica verdadeira.

## 3. Limitações do pacote

O LEIA-ME informa que materiais estão incompletos, que houve conversas em calls, DMs e ferramentas canceladas, que algumas pessoas não lembram motivos, que mensagens podem refletir memória e que exports removeram anexos, reações e assinaturas. A exportação ocorreu em 2026, mas as datas históricas são as datas dos eventos nos documentos.

## 4. Inventário e análise das fontes

- Documento de arquitetura de 2019: descreve monólito Laravel/Blade, Postgres, schema por clínica, cron, anexos locais, autenticação e planos futuros. É fonte histórica; os planos de app GraphQL e microsserviço não comprovam implementação.
- Ata de 2019: registra explicitamente a escolha do monólito/Blade e do schema por clínica, com alternativas e motivos ligados a prazo, experiência do time e isolamento de dados.
- Ata de 2022: registra o incidente como contexto para avaliar tenancy; compara quatro opções e escolhe schema único com tenant_id e escopo global, condicionando a migração à criptografia.
- E-mail da DPO: recomenda criptografia de campo para CPF/notas, hash com chave para busca, conversão antes da unificação, testes de isolamento e controle de acesso ao banco.
- Slack #arquitetura: registra evolução de lembretes, canais, API, autenticação, infraestrutura, anexos/sessões, incidentes de deploy e operação até 2025.
- Slack #geral: registra incidentes e decisões sobre fuso, experimento Meilisearch, WhatsApp/fallback e retrospectiva de economia.
- Postmortem: documenta o deploy de 12/04/2022, impacto em 380 schemas, causas raiz e ações ainda em andamento.

## 5. Síntese documental

A documentação sugere uma evolução em ondas, sem concluir ainda a implementação:

1. MVP monolítico com Blade e isolamento por schema.
2. Lembretes inicialmente síncronos, depois fila Redis/worker.
3. Abstração de canais e SMS.
4. API REST versionada e autenticação Sanctum no monólito.
5. Migração de VPS para AWS e adoção de S3/Redis após problemas de múltiplas instâncias.
6. Incidente de migration por schema em 2022.
7. Criptografia de campos como pré-condição de unificação.
8. Escolha documental de schema único com tenant_id.
9. Experimento de Meilisearch revertido.
10. WhatsApp principal com fallback SMS.
11. Ajustes operacionais em jobs e Compose.

Essa sequência é uma hipótese cronológica documental; o Passo 6 deverá confirmar mudanças, hashes, datas e reversões no Git.

## 6. Motivações e alternativas documentadas

| Candidata | Motivação documentada | Alternativas efetivamente mencionadas |
|---|---|---|
| 001 | Prazo de três meses, experiência do time e telas simples | Node + React SPA |
| 002 | Isolamento forte de dados sensíveis/LGPD | Banco único com clinica_id |
| 003 | Duplicidade e lentidão do envio síncrono | Database queue, SQS, Redis |
| 004 | Baixa leitura de e-mail e necessidade de SMS/futuro WhatsApp | Melhorar texto/horário do e-mail |
| 005 | Contrato estável para app sem atualização forçada | Versão no header |
| 006 | Revogação de tokens e dependência oficial Laravel | JWT com blacklist/refresh |
| 007 | Não há alternativa explicitamente documentada no rastro analisado | Needs Input preliminar |
| 008 | Duas instâncias quebraram disco local e sessões em arquivo | Manter uma instância temporariamente; S3 e Redis escolhidos |
| 009 | Tempo de migration cresce e deploy tem estado misto | Paralelismo por schema, banco por clínica, RLS, tenant_id global |
| 010 | Reduzir exposição de dados após unificação e preservar busca por CPF | Criptografia em repouso foi considerada insuficiente |
| 011 | Busca tolerante a erros de nome | Banco atual; experimento limitado a duas semanas |
| 012 | SMS caro e menor leitura; WhatsApp com maior resultado no piloto | Dois BSPs e Cloud API direta |
| 013 | Worker matava jobs antes do timeout do job e havia repetição | Ajuste de timeout, tries, backoff e retry_after |
| 014 | Inicialização de dev mais reproduzível | Alternativa não registrada |

Ausência de alternativa documentada não significa que nenhuma foi considerada.

## 7. Consequências relatadas

- MVP no ar para três clínicas: EV-SLACK-002.
- Fila reduziu o comando a cerca de três segundos e cessou reclamações de duplicidade: EV-SLACK-004.
- Duas instâncias expuseram falhas de disco/sessão; S3/Redis permitiram retorno ao balanceador: EV-SLACK-010/011.
- Migration de 2022 causou erros 500, falhas de lembretes, 112 chamados e atrasos: EV-PM-001/002.
- Sentry detectou e agrupou erros; jobs Redis puderam ser reprocessados: EV-PM-003.
- Meilisearch teve ganho pequeno, exigiu manutenção e foi revertido: EV-SLACK-013/014.
- Piloto WhatsApp reduziu faltas de 18% para 11%, conforme relato do Slack; ainda precisa ser corroborado.
- Ajuste de jobs foi relatado como eliminando jobs presos: EV-SLACK-017.
- Compose foi testado do zero sem erro: EV-SLACK-018.

Resultados relatados não são automaticamente consequências comprovadas da decisão sem cruzamento com código/Git.

## 8. Decisões candidatas

Foram identificadas 14 candidatas, listadas em investigacao/decisoes-candidatas.md. Todas estão pendentes de investigação complementar. Nenhuma foi numerada como ADR e nenhuma recebeu status oficial.

O experimento Meilisearch é o principal candidato provisório a descarte: tem evidência de experimento e reversão, mas sua elegibilidade pela regra dos 3 Es dependerá da análise do Git e do julgamento arquitetural.

## 9. Divergências e lacunas

Há quatro divergências registradas:

- economia de RDS como motivo versus efeito colateral;
- estados de tenancy em 2019 e 2022;
- condição de criptografia versus confirmação de conversão;
- envio síncrono de 2019 versus fila de 2020.

Há nove lacunas preliminares, incluindo implementação no HEAD, conclusão da migração, conversão de dados, vigência do WhatsApp, classificação do Compose e material ausente de calls/DMs.

A maioria não deve ser convertida em Needs Input definitivo antes de Git e código.

## 10. Pistas para o histórico Git

- Buscar commits dos componentes e termos: tenancy, tenants:migrate, tenant_id, BelongsToTenant, encrypted, cpf_hash, Redis, queue, worker, CanalLembrete, Twilio, Sanctum, api/v1, S3, temporaryUrl, Meilisearch, Scout, WhatsApp, timeout, retry_after, entrypoint, migrate e seed.
- Confirmar introdução e remoção do schema por clínica.
- Confirmar sequência de criptografia, conversão e unificação.
- Localizar commits da migração VPS/AWS e do S3/Redis.
- Confirmar três reverts do Meilisearch.
- Confirmar existência dos componentes da API, canais e infraestrutura no HEAD.
- Comparar datas dos rastros com datas de autoria/commit.
- Validar todos os hashes e caminhos que serão citados futuramente.

## 11. Pistas para engenharia reversa

Investigar estados anterior/posterior de:

- middleware e escopo de tenant;
- migrations e modelos;
- jobs, filas, locks e canais;
- rotas API e autenticação;
- armazenamento de anexos e sessões;
- criptografia/hash;
- busca;
- WhatsApp/SMS;
- entrypoint e Compose.

Nenhum caminho adicional foi inventado como evidência; termos acima são perguntas de busca.

## 12. Auditoria

A auditoria documental confirmou que as fontes existem, as localizações apontam para arquivos reais e as afirmações foram separadas entre evidência direta e pendência de confirmação. Não foram identificados erros reais da IA nesta etapa. Não houve revisão humana externa; a checagem foi realizada pelo agente desta execução e permanece sujeita a auditoria futura.

## 13. Pendências

- Executar Passo 6, reconstrução cronológica do Git.
- Executar Passo 7, engenharia reversa histórica e do HEAD quando aplicável.
- Reavaliar 3 Es, ciclos de vida e relações.
- Confirmar implementação e vigência.
- Registrar erros reais da IA se ocorrerem.
- Não criar ADRs definitivas antes dessas etapas.

## 14. Checklist

- [x] Oito fontes inventariadas e lidas.
- [x] LEIA-ME analisado primeiro.
- [x] Limitações registradas.
- [x] 28 evidências documentais catalogadas.
- [x] 15 afirmações rastreáveis registradas.
- [x] Timeline documental preliminar produzida.
- [x] 14 candidatas identificadas sem aprovação definitiva.
- [x] Motivações, alternativas e consequências separadas.
- [x] 4 divergências e 9 lacunas registradas.
- [x] Relações possíveis e pistas Git/código preparadas.
- [x] Nenhum status ADR definitivo atribuído.
- [x] Nenhuma ADR/HLD/C4 definitivo produzido.
- [x] Fontes originais preservadas.
- [x] Investigação Git aprofundada não executada.
- [x] Transferência para Passo 6 preparada.

**Status documental:** CONCLUÍDO.
